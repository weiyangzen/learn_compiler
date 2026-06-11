# Research: sources/bpf-next/drivers/dma/pch_dma.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/pch_dma.c`
PCI DMAengine driver for Intel Topcliff / LAPIS PCH DMA controllers, using hardware descriptors chained through a DMA pool and per-channel tasklets.

- Important symbols/config:
  `struct pch_dma_desc_regs` matches the HW descriptor/register block: device addr, memory addr, size, next.
  `struct pch_dma_desc` adds dmaengine metadata plus a `tx_list` for SG chains.
  `struct pch_dma_chan` maintains `active_list`, `queue`, and `free_list`, plus direction and error state.
  Mode/control macros (`DMA_CTL0_*`, `DMA_DESC_*`) define one-shot vs scatter-gather operation and descriptor encoding.
- Dependencies/integration:
  PCI probe selects channel count from device ID table, maps BAR1, allocates a descriptor pool, registers one `dma_device`, and exposes slave-SG only.
  Power-management hooks snapshot/restore controller and channel registers.
- Risks:
  Visible API bug: `pd_tx_submit()` returns `0` and never assigns a cookie with `dma_cookie_assign()`, so dmaengine cookie tracking/status look broken in this snapshot.
  IRQ error handling for channels ≥8 uses `DMA_STATUS2_ERR(i)` with the full channel index, which is suspicious given the `STS2` bit layout.
  `pd_prep_slave_sg()` hard-fails on segment sizes above width-specific maxima; no fragmentation support is visible.
  The driver assumes channels are idle before freeing resources and uses `BUG_ON()` for invariant violations.
- Study notes:
  Submission model is immediate: if no active work, the descriptor starts in `tx_submit`; otherwise it is enqueued.
  SG chaining is done in software by linking `prev->regs.next |= desc->txd.phys` and keeping child descriptors on `first->tx_list`.
