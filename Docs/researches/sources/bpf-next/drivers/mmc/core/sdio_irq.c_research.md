# Research: sources/bpf-next/drivers/mmc/core/sdio_irq.c

Source group: `group-002315-4bff6d8f1173`
Grouped report: `Docs/researches/groups/group-002315-4bff6d8f1173_research.md`

## `sources/bpf-next/drivers/mmc/core/sdio_irq.c`
Purpose: SDIO interrupt infrastructure, covering IRQ polling/threading, pending-bit dispatch, handler registration, and the single-function fast path. Important symbols: `process_sdio_pending_irqs()`, `sdio_irq_thread()`, `sdio_signal_irq()`, `sdio_claim_irq()`, `sdio_release_irq()`, `sdio_card_irq_get/put()`, `sdio_single_irq_set()`. Dependencies: CMD52 status reads through `mmc_io_rw_direct()`, workqueues, kthreads, host ops `enable_sdio_irq()`/`ack_sdio_irq()`, and card suspend/remove state. Integration role: mediates between controller IRQ capability and per-function handlers, including polling fallback for non-SDIO-aware hosts. Risks: handlers run with host already claimed, so driver code must avoid recursive claiming; broken polling quirk injects dummy reads; interrupt enable sequencing is stateful across thread/workqueue and suspend paths. Study notes: the fast path bypasses CCCR pending-bit reads when exactly one function IRQ is registered and the host already signaled an IRQ.
