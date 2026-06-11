# Research: sources/bpf-next/include/linux/seqlock_types.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/seqlock_types.h`
- Purpose: type-only companion for sequence counters and seqlocks, separated from the operational API.
- Important symbols/configuration: defines `seqcount_t`, `seqcount_{raw_spinlock,spinlock,rwlock,mutex}_t`, `__SEQ_LOCK`, and `seqlock_t` via `context_lock_struct(seqlock)`. Comments document core constraints: writers must be serialized/non-preemptible, and plain seqcounts are unsafe for pointer-bearing protected data.
- Dependencies/integration/risk/study notes: integrates with lockdep, mutex, and spinlock type headers. Risk is conceptual misuse: the comments are part of the contract, especially the pointer-safety limitation and PREEMPT_RT accommodation. Study this before `seqlock.h` if you want the raw data model first.
