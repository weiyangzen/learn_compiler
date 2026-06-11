# Research: sources/bpf-next/include/linux/rwbase_rt.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rwbase_rt.h`
Purpose: PREEMPT_RT shared base for rwlock/rwsem-style reader-writer primitives implemented atop rtmutex and reader counters. Important symbols: `READER_BIAS`, `WRITER_BIAS`, `struct rwbase_rt`, initializer macros, and lock-state helpers `rw_base_is_locked`, `rw_base_is_write_locked`, `rw_base_is_contended`.
Dependencies/integration: included by RT implementations of `rwlock` and `rwsem`. Risks/study notes: semantics hinge on bias encoding in `atomic_t readers`; contended/locked checks are value-based, not waiter-queue based.
