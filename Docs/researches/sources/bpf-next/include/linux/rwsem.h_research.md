# Research: sources/bpf-next/include/linux/rwsem.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rwsem.h`
Purpose: public read-write semaphore API and type definitions, with distinct classic and PREEMPT_RT implementations plus guard helpers. Important symbols: `struct rw_semaphore`, `DECLARE_RWSEM`, `init_rwsem`, `rwsem_is_locked`, `down_read/down_write`, trylock/killable/interruptible variants, `up_read/up_write`, `downgrade_write`, nested-lock variants, and lock-guard macros.
Dependencies/integration: central sleeping reader-writer lock used across the kernel; classic path uses atomic counts/owner/waiter list and optional optimistic spinning, RT path uses `rwbase_rt`. Risks/study notes: ownership/contended semantics differ across RT vs non-RT builds; this header also exposes many lockdep-aware helper forms, so the chosen API variant affects correctness diagnostics.
