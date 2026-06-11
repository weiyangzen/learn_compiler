# Research: sources/bpf-next/include/linux/shdma-base.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/shdma-base.h`
- Purpose: shared base abstractions for SH-family DMAEngine drivers.
- Important symbols: PM state enum `shdma_pm_state`; embedded object contracts `struct shdma_slave`, `shdma_desc`, `shdma_chan`, `shdma_dev`; driver vtable `struct shdma_ops`; lifecycle helpers `shdma_init()`, `shdma_chan_probe()`, `shdma_request_irq()`, `shdma_cleanup()`.
- Dependencies/configuration: builds on dmaengine core and is optionally filter-capable under `CONFIG_SH_DMAE_BASE`.
- Integration role: concrete SH DMA drivers embed these structs and implement `shdma_ops` so generic queueing, channel management, and IRQ plumbing can be shared.
- Risks: comments explicitly require embedding rather than standalone use; misuse of atomic-context callbacks (`desc_setup`, `start_xfer`, `chan_irq`) can violate locking/sleeping assumptions.
- Study notes: `struct shdma_desc` stores both dmaengine-facing `async_tx` and SH-specific bookkeeping (`chunks`, `mark`, `cyclic`, `partial`), showing where generic and hardware-specific layers meet.
