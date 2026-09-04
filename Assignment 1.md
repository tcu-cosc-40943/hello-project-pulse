## Part 1: Read one package with the agent

I generated an explanation on `frontend/src/stores`.

Here's what Claude Code said about the `settings.ts` file within `stores/`
```
`settings` [settings.ts](frontend/src/stores/settings.ts) - The user's currently-selected course/section (`defaultCourseId`, `defaultSectionId`), with a rule that changing the course clears the section
```
Here, the 'rule' that Claude talks about is simply a comment stating the intended functionality, not the functionality of the code. To make sure the website executes in accordance with the rule mentioned in the comments, the site has to specifically call `setDefaultCourseIdAndResetSection` to clear the section as opposed to the other `setDefaultCourseId`w hich does not clear the section, only sets `defaultCourseId.value`.

Evidence for this:
In line 25, in `settings.ts`, it states the intended mechanism as a rule. Lines 17:27, declare two different functions without any mechanism to differentiate a backend-initiated call and UI-initiated call.

## Part 2: Open a well-formed issue

### Title
`unlockSection`/`unlockUseCase` report "not allowed" when the lock already auto-expired

### Body
`DocumentSectionService.unlockSection` (L92-108) and its duplicate `UseCaseService.unlockUseCase`
(L138-153) call `findSectionLock`/`findUseCaseLock` first, which silently clears the lock
(`lockedBy = null`) if it's past `expiresAt`. The method then reads `ownerId = lock.getLockedBy()`
— now `null` — and throws:

```java
throw new SectionUnlockNotAllowedException("Only the lock owner or an instructor can unlock this section.");
```

So a student who locked a section, let the TTL lapse, then clicks "Unlock" is told they don't own
the lock — when they did, and it was already released out from under them. Contrast this with
`updateDocumentSectionContent` (same file, ~L131), which hits the identical auto-expire step but
throws the accurate `SectionLockRequiredException("You must first lock this document section...")`.
Two sibling methods, same underlying state, different (one wrong) message. The whole lock/expire/
unlock block is duplicated verbatim between `DocumentSectionService` and `UseCaseService`, so the
bug exists in both places at once.

### To see it
Lock a section as a student, wait past the lock TTL then unlock as that same student → `SectionUnlockNotAllowedException`, not a
success/no-op.

### Suggested fix
Check `isLocked(now)` before the ownership check — if already unlocked/expired, treat unlock as a
no-op success instead of a permission error. Since the logic is duplicated, consider extracting one
shared helper for both services.
