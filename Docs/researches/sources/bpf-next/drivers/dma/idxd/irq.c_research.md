# Research: sources/bpf-next/drivers/dma/idxd/irq.c

Source group: `group-001264-c46a76dfbe29`
Grouped report: `Docs/researches/groups/group-001264-c46a76dfbe29_research.md`

## `sources/bpf-next/drivers/dma/idxd/irq.c`
Purpose: threaded IRQ and deferred-work path for Intel IDXD/DSA work queues and device-level interrupts. It handles halt/error/perfmon/event-log causes, manages descriptor completion flow, and recovers from interrupt-handle revocation.

Important symbols/configuration:
- `idxd_misc_thread()` is the top-level device interrupt handler for `IDXD_INTCAUSE_OFFSET` cause bits like `IDXD_INTC_ERR`, `IDXD_INTC_HALT_STATE`, `IDXD_INTC_EVL`, `IDXD_INTC_PERFMON_OVFL`, and `IDXD_INTC_INT_HANDLE_REVOKED`.
- `idxd_wq_thread()` is the per-WQ threaded IRQ consumer for submitted kernel descriptors, processing `pending_llist` and `work_list`.
- `idxd_halt()`, `idxd_device_reinit()`, and `idxd_device_flr()` implement recovery paths for software reset, FLR, or unrecoverable halt.
- `idxd_int_handle_revoke()` plus `idxd_int_handle_revoke_drain()` manage MSI-X interrupt handle refresh, pausing kernel WQ submissions via `percpu_ref_kill()/reinit()`.
- EVL fault handling is split across `process_evl_entries()`, `process_evl_entry()`, and `idxd_evl_fault_work()`.

Dependencies:
- Heavy coupling to `idxd.h` state objects (`idxd_device`, `idxd_wq`, `idxd_irq_entry`, `idxd_desc`) and `registers.h` MMIO layouts.
- Calls into submission/completion helpers such as `idxd_submit_desc()`, `idxd_desc_complete()`, `idxd_wq_flush_descs()`, `idxd_wq_quiesce()`, `idxd_copy_cr()`, `perfmon_counter_overflow()`.
- Uses kernel workqueues, `llist`, `list_head`, `percpu_ref`, completions, MMIO read/write helpers.

Integration role:
- Bridges hardware interrupt causes into driver state transitions and DMA completion semantics.
- Ensures kernel-submitted descriptors survive transient interrupt-handle churn or are force-aborted cleanly.
- Connects EVL fault records back to user PASID/completion-record state.

Risks:
- Concurrency is subtle around `pending_llist`, `work_list`, and `IDXD_COMP_DESC_ABORT`; correctness depends on exact lock ordering and status conventions.
- `idxd_evl_fault_work()` leaks `fault` if `copy_size == 0` because it returns before `kmem_cache_free()`.
- Recovery paths mutate device/WQ state asynchronously; callers must tolerate descriptors being aborted or WQs quiesced unexpectedly.
- The dedicated-WQ `udelay(100)` ordering assumption is hardware-timing sensitive.

Study notes:
- Read this with `submit.c`; submission paths intentionally enqueue descriptors before ringing hardware so this file can reconcile completions.
- Track the distinction between device-wide causes in `idxd_misc_thread()` and per-WQ descriptor completion in `idxd_wq_thread()`.
