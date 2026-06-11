# Research: sources/bpf-next/arch/powerpc/platforms/cell/spufs/fault.c

Source group: `group-000843-2cbf0c281a1f`
Grouped report: `Docs/researches/groups/group-000843-2cbf0c281a1f_research.md`

## `sources/bpf-next/arch/powerpc/platforms/cell/spufs/fault.c`
- Purpose: bottom-half handling for SPU-generated faults/events after the hardware IRQ path has stashed state into `ctx->csa`.
- Important symbols: `spufs_handle_event()`, `spufs_handle_class0()`, `spufs_handle_class1()`.
- Dependencies/config: uses `force_sig_fault`, `hash_page`, `copro_handle_mm_fault`, `ctx->ops->restart_dma()`, and event bits like `SPE_EVENT_SPE_DATA_STORAGE`.
- Integration role: called from the run loop in `run.c` after wakeup on stop/fault conditions; converts hardware/class events into signals or event-return flags.
- Risks: `spufs_handle_class1()` deliberately drops `ctx->state_mutex` while faulting in memory, then reacquires it and must repair bookkeeping; current task’s `mm` is assumed for fault handling.
- Study notes: distinguish “event-enabled” contexts, which surface events to userspace, from default contexts, which get synchronous signals.
