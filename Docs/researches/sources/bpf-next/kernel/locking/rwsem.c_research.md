# Research: sources/bpf-next/kernel/locking/rwsem.c

Source group: `group-003921-8e3a10701592`
Grouped report: `Docs/researches/groups/group-003921-8e3a10701592_research.md`

## `sources/bpf-next/kernel/locking/rwsem.c`
- Purpose: public rw_semaphore implementation, with one algorithm for non-RT and an RT-backed substitution using `rwbase_rt.c`.
- Important symbols/config: non-RT count bits `RWSEM_WRITER_LOCKED/WAITERS/HANDOFF/READFAIL`, owner flags `RWSEM_READER_OWNED/NONSPINNABLE`, waiter type `struct rwsem_waiter`, wake logic `rwsem_mark_wake()`, acquisition slowpaths `rwsem_down_read_slowpath()` and `rwsem_down_write_slowpath()`, owner spinning helpers under `CONFIG_RWSEM_SPIN_ON_OWNER`, and exported APIs `down_read*`, `down_write*`, `up_*`, `downgrade_write()`. The entire implementation splits on `CONFIG_PREEMPT_RT`.
- Dependencies: non-RT path uses `osq_lock`, lock events, scheduler/hung-task/tracing, and lockdep; RT path includes `rtmutex.c` and `rwbase_rt.c`.
- Integration role: this is the kernel rwsem facade. On non-RT it is a bespoke mixed reader/writer algorithm with handoff and reader stealing; on RT it becomes an rtmutex-based design optimized for PI and bounded semantics.
- Risks: non-RT semantics are nuanced: reader-owner field is partly advisory, writer handoff is conditionally forced, and reader wake batching can interact with fairness. RT and non-RT behaviors differ materially, so bugs can be config-specific.
- Study notes: keep the two halves separate mentally. For non-RT, start with count bit layout and wake rules. For RT, focus on the wrapper macros and let `rwbase_rt.c` drive understanding.
