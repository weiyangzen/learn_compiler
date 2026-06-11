# Research: sources/bpf-next/include/linux/seqlock.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seqlock.h`
- Purpose: implementation API for sequence counters and seqlocks, covering lockless readers, serialized writers, associated-lock seqcounts, latch seqcounts, and scoped helper patterns.
- Important symbols/configuration: defines init macros and helpers for `seqcount_t` and `seqcount_LOCKNAME_t`, reader APIs (`read_seqcount_begin/retry`, raw variants), writer APIs (`write_seqcount_begin/end`, barrier/invalidate), latch APIs (`seqcount_latch_t`), full `seqlock_t` reader/writer APIs, and scoped retry helpers like `scoped_seqlock_read()`. Behavior is sensitive to `CONFIG_DEBUG_LOCK_ALLOC`, `CONFIG_PREEMPT_RT`, and KCSAN instrumentation.
- Dependencies/integration/risk/study notes: integrates with lockdep, preemption control, spinlocks/mutexes/rwlocks, and memory-ordering primitives. Risks are high: correctness depends on exact writer serialization, non-pointer-data rule for seqcount readers, PREEMPT_RT special handling, and barrier discipline. Study in this order: plain `seqcount_t`, associated-lock seqcounts, `seqlock_t`, then latch/scoped helpers.
