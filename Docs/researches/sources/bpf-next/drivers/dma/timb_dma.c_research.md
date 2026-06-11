# Research: sources/bpf-next/drivers/dma/timb_dma.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/timb_dma.c`
Implements a Timberdale FPGA platform DMAengine driver with per-channel descriptor pools, SG slave transfers, IRQ/tasklet completion, and platform-data-based channel layout.

- Purpose: exposes Timberdale RX/TX DMA instances as `dmaengine` slave channels; even channel IDs are RX (`DMA_DEV_TO_MEM`), odd are TX (`DMA_MEM_TO_DEV`).
- Important symbols/configuration: `struct timb_dma`, `struct timb_dma_chan`, `struct timb_dma_desc`; register map macros like `TIMBDMA_ISR/IPR/IER`, RX/TX per-instance offsets, `TIMB_DMA_DESC_SIZE`; `td_probe()` consumes `struct timb_dma_platform_data` and computes channel MMIO base from instance/role.
- Descriptor model: each software descriptor owns a small DMA-mapped byte array (`desc_list`) encoding hardware descriptors in `td_fill_desc()`; last element sets bit `0x02`, base control byte is `0x21`.
- Execution path: `td_prep_slave_sg()` validates SG entries, fills descriptor bytes, syncs for device; `td_tx_submit()` moves first request to `active_list` or queues it; `__td_start_dma()` programs RX/TX descriptor address registers and optionally enables per-channel IRQ; completion runs through tasklet/`td_issue_pending()`.
- Dependencies/integration: uses generic `dmaengine.h` helper APIs (`dma_cookie_*`, `dma_descriptor_unmap`, callbacks), platform resources (`request_mem_region`, `ioremap`, IRQ), and Timberdale platform data from `<linux/timb_dma.h>`.
- Risks: `td_prep_slave_sg()` checks `desc_usage > td_desc->desc_list_len` before writing, so exact-boundary overflow is possible because the subsequent `TIMB_DMA_DESC_SIZE` write can run past the buffer; `tdchantotd()` reconstructs parent by pointer arithmetic, tightly coupling layout to flexible-array packing; TX stop is explicitly unsupported in `__td_finish()`.
- Study notes: track the three lists (`active_list`, `queue`, `free_list`) and the split completion paths (`td_issue_pending()` polling/ack path vs `td_tasklet()` IRQ path); channel-direction validation is based entirely on platform data and channel parity.
