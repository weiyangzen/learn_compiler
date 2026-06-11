# Research: sources/bpf-next/kernel/bpf/rqspinlock.h

Source group: `group-003905-bca6179c9bcd`
Grouped report: `Docs/researches/groups/group-003905-bca6179c9bcd_research.md`

## `sources/bpf-next/kernel/bpf/rqspinlock.h`

This header contributes a single helper, `try_cmpxchg_tail()`, for atomically replacing only the qspinlock tail field while preserving the current locked/pending bits. It reads `lock->val`, checks whether `_Q_TAIL_MASK` still matches the expected `tail`, synthesizes a new word from `(old & _Q_LOCKED_PENDING_MASK) | new_tail`, and retries with `atomic_try_cmpxchg_relaxed()`.

Dependencies are explicit: it includes `../locking/qspinlock.h` and relies on qspinlock bit layout macros like `_Q_TAIL_MASK` and `_Q_LOCKED_PENDING_MASK`. Its integration role is narrow but important: `rqspinlock.c` uses it during timeout recovery to collapse a wait queue head back to an empty tail without trampling concurrent lock/pending-bit updates.

Main risk is correctness under concurrent mutation of the full lock word; the helper intentionally uses relaxed ordering and depends on prior publication ordering from the queue node initialization path. Study note: read this together with the timeout path in `resilient_queued_spin_lock_slowpath()` because the header only makes sense in that recovery protocol.
