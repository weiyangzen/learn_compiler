# Research: sources/bpf-next/drivers/misc/genwqe/card_ddcb.c

Source group: `group-002304-ef2de321089c`
Grouped report: `Docs/researches/groups/group-002304-ef2de321089c_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_ddcb.c`
- Purpose: core GenWQE DDCB queue engine. It allocates request wrappers, manages the ring of hardware DDCBs, computes/validates iCRC/vCRC, waits for completion, purges timed-out work, owns the queue worker thread, and wires PF/VF IRQ handlers plus service-layer bring-up/teardown.
- Important symbols/configuration: `queue_empty()`, `queue_enqueued_ddcbs()`, `queue_free_ddcbs()` define the ring semantics with one-slot-empty full detection; `enqueue_ddcb()` uses `cmpxchg()` on `icrc_hsi_shi_32` and either links via `DDCB_NEXT_BE32` or “taps” the queue through `IO_QUEUE_OFFSET`; `genwqe_check_ddcb_queue()` is the completion path; `__genwqe_enqueue_ddcb()`, `__genwqe_wait_ddcb()`, `__genwqe_purge_ddcb()`, `__genwqe_execute_raw_ddcb()` are the exported execution lifecycle.
- Dependencies/integration: relies heavily on `struct ddcb` layout/macros from `card_ddcb.h`, MMIO/DMA helpers from `card_base.h`/`card_utils.c`, Linux waitqueues/spinlocks/kthreads/MSI, and request state embedded in `struct ddcb_requ`/`struct genwqe_ddcb_cmd`. `card_dev.c` calls into the raw/translated execute path; debugfs/sysfs observe queue state.
- Risks/study notes: correctness depends on big-endian field handling and barrier placement (`wmb()`, `barrier()`); timeout/purge paths are subtle because hardware may have fetched but not completed; `queue_wake_up_all()` appears to wake `ddcb_waitqs[queue->ddcb_act]` repeatedly instead of iterating `i`, worth checking; several comments note soft-lockup risk and hardware-version quirks (`xdir`, ATS vs old ASIV layout).
