# Research: sources/bpf-next/sound/soc/sprd/sprd-mcdt.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sprd/sprd-mcdt.c`
- Purpose: Spreadtrum MCDT controller driver exposing channel allocation plus FIFO, interrupt, and DMA control for 10 ADC and 10 DAC channels. Important symbols are the register map macros, `struct sprd_mcdt_dev`, exported channel APIs, and the per-channel helpers for watermarking, DMA route/ack selection, FIFO status, and interrupt handling.
- Dependencies/integration: platform driver matched by `"sprd,sc9860-mcdt"`, Linux MMIO/IRQ APIs, and the public client ABI in `sprd-mcdt.h`. Other audio code can request channels, use `fifo_phys` for DMA, and switch between manual FIFO access, interrupt-driven refill/drain, or hardware DMA.
- Risks/study notes: global `sprd_mcdt_chan_list` is shared across all devices, and `remove()` deletes the whole global list rather than only this device’s channels; callbacks run under `spin_lock`, so they must not sleep or re-enter MCDT paths; manual read/write paths silently round `size` down to 32-bit words and do not validate watermark ranges; `sprd_mcdt_chan.dma_chan` is defined in the header but never updated here.
