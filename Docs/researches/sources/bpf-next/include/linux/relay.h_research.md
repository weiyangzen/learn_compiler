# Research: sources/bpf-next/include/linux/relay.h

Source group: `group-003807-90b77a2bb0f1`
Grouped report: `Docs/researches/groups/group-003807-90b77a2bb0f1_research.md`

## `sources/bpf-next/include/linux/relay.h`
Purpose: public API and core data structures for the relay subsystem, a per-CPU buffered logging/streaming mechanism. Important symbols are `struct rchan_buf`, `struct rchan`, `struct rchan_callbacks`, the inline fast paths `relay_write()`, `__relay_write()`, `relay_reserve()`, and the version marker `RELAYFS_CHANNEL_VERSION`; dependencies include per-CPU support, krefs, wait queues, irq work, VFS, and polling. Integration role is to let kernel subsystems expose high-rate trace/log channels via callback-managed files, with implementation in `kernel/relay.c`. Risks are concurrency and context sensitivity: callers must pick the right write API for IRQ/preemption context, the callbacks are partially mandatory, and buffer rollover semantics rely on `relay_switch_subbuf()` behavior not visible here.
