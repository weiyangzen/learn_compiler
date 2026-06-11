# Research: sources/bpf-next/drivers/dma/mcf-edma-main.c

Source group: `group-001266-17fc89ac2f25`
Grouped report: `Docs/researches/groups/group-001266-17fc89ac2f25_research.md`

## `sources/bpf-next/drivers/dma/mcf-edma-main.c`
- Purpose: ColdFire-specific Freescale eDMA platform driver; wires generic `fsl-edma-common` logic into platform data, MMIO registers, IRQ layout, and dmaengine registration.
- Important symbols: `EDMA_CHANNELS=64`; `mcf_edma_tx_handler()` reads `inth`/`intl` as a 64-bit pending bitmap and dispatches `fsl_edma_tx_chan_handler()`; `mcf_edma_probe()` allocates `struct fsl_edma_engine` with flexible channel storage, sets `big_endian=1`, initializes per-channel TCD pointers, and publishes slave/cyclic dmaengine ops.
- Dependencies/integration: depends on platform data `struct mcf_edma_platform_data`, named IRQ resources (`edma-tx-*`, `edma-err`), and helper APIs from `fsl-edma-common.h`; exports `mcf_edma_filter_fn()` for DMA channel lookup by `srcid`.
- Risks/study notes: `mcf_edma_err_handler()` returns `IRQ_NONE` if `errh` is empty even after handling `errl`; upper-half error channels only set `status = DMA_ERROR` and skip `fsl_edma_err_chan_handler()`; IRQ setup uses `ret |= request_irq(...)`, which can blur the first error and does not unwind partially requested IRQs on failure.
