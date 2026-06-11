# Research: sources/bpf-next/drivers/dma/txx9dmac.c

Source group: `group-001275-afb38b3ceb91`
Grouped report: `Docs/researches/groups/group-001275-afb38b3ceb91_research.md`

## `sources/bpf-next/drivers/dma/txx9dmac.c`
Main DMAengine driver for Toshiba TXx9 DMAC, supporting both memcpy and slave SG modes, 32-bit or 64-bit register layouts, chained descriptors, and either shared-device or per-channel IRQ topologies.

- Purpose: wraps TXx9 DMA controller channels as separate `dma_device` instances, with one optional public memcpy channel and private slave channels.
- Important symbols/configuration: register accessor layers (`channel*_readl/readq`, `dma*_readl`), `TXX9_DMA_MAX_COUNT`, `TXX9_DMA_INITIAL_DESC_COUNT`, queue helpers like `txx9dmac_first_active()`; probe split between controller `txx9dmac_probe()` and per-channel `txx9dmac_chan_probe()`.
- Descriptor model: `struct txx9dmac_desc` contains one hardware descriptor plus a `tx_list` of chained child descriptors; `txx9dmac_prep_dma_memcpy()` and `txx9dmac_prep_slave_sg()` build linked chains by writing the next descriptor address into `CHAR`.
- Execution path: descriptors are queued by `txx9dmac_tx_submit()`, then `txx9dmac_issue_pending()` either starts the controller (`txx9dmac_dostart()`) or dynamically extends the active chain (`txx9dmac_chain_dynamic()`) when hardware supports SMPCHN.
- Completion/error handling: tasklets scan hardware `CSR`/`CHAR` state in `txx9dmac_scan_descriptors()` to identify completed descriptors; abnormal chain completion goes through `txx9dmac_handle_error()`, which logs, clears error bits, restarts, and then pretends the bad descriptor completed successfully.
- Dependencies/integration: depends on `txx9dmac.h` for register structs/bit definitions and on platform data objects linking channel devices to the controller device; uses `dmaengine` mapping/cookie/callback helpers extensively.
- Risks: error handling intentionally converts hardware faults into logical completion, so callers do not see DMA errors; descriptor allocation is partly dynamic (`GFP_ATOMIC`) if freelist scan fails, which can hide resource sizing issues; memcpy preparation includes SoC-specific transfer-size workarounds that are easy to miss during behavior analysis.
- Study notes: understand the distinction between simple-chain vs full descriptor mode from the header, because much of the control-bit behavior (`INTENT`, `SMPCHN`, per-desc `CCR`) changes under that compile-time switch.
