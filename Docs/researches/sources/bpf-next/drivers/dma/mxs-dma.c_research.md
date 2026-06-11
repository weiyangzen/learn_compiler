# Research: sources/bpf-next/drivers/dma/mxs-dma.c

Source group: `group-001267-31e37c9b92c1`
Grouped report: `Docs/researches/groups/group-001267-31e37c9b92c1_research.md`

## `sources/bpf-next/drivers/dma/mxs-dma.c`
Freescale/NXP MXS APBH/APBX DMA controller driver supporting slave SG, cyclic DMA, and a special “PIO mode” where DMA writes peripheral registers.

- Important symbols/config:
  `struct mxs_dma_ccw` is the hardware command/control word format; `bits`, `xfer_bytes`, `bufaddr`, and `pio_words[]` define each segment.
  `struct mxs_dma_chan` tracks one logical channel, one reusable async descriptor, CCW storage, IRQ, status, and semaphore/cyclic flags.
  `HW_APBHX_CHn_*()` macros abstract per-version/per-controller register layouts.
- Dependencies/integration:
  Uses DT compatibles for i.MX23/i.MX28 APBH/APBX, `of_dma` controller registration, `stmp_reset_block()`, per-channel IRQs, and common `dmaengine` APIs.
  Exposes `device_prep_slave_sg`, `device_prep_dma_cyclic`, pause/resume/terminate, and computes residue for cyclic mode from BAR.
- Risks:
  `device_issue_pending = mxs_dma_enable_chan` means issuing pending directly kicks hardware; there is no separate queued descriptor list.
  `mxs_dma_prep_slave_sg()` multiplexes normal SG and PIO programming via `DMA_TRANS_NONE`; the PIO path treats `sgl` as raw words, which is specialized and easy to misuse.
  Visible probable typo: `dmaenginem_async_device_register()` looks inconsistent with standard `dma_async_device_register()`.
  Reset handling contains controller-specific stalls/workarounds, especially APBX `READ_FLUSH`.
- Study notes:
  Cyclic mode relies on semaphores and IRQ-time semaphore replenishment rather than descriptor rewriting.
  The long comment above `mxs_dma_prep_slave_sg()` explains the expected append/ACK calling convention; that behavior is central to understanding chained submissions.
