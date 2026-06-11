# Research: sources/bpf-next/drivers/spi/spi-dw-dma.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-dw-dma.c`
- Purpose: DMA backend for Synopsys DW SPI core, providing channel discovery, capability probing, setup/teardown, and DMA transfer execution for both Medfield-specific and generic DMAEngine environments.
- Important symbols: `dw_spi_dma_caps_init()` validates DMA directions and computes `dws->dma_sg_burst`/`dma_addr_widths`; `dw_spi_dma_maxburst_init()` programs `DW_SPI_DMARDLR`/`DW_SPI_DMATDLR`; `dw_spi_can_dma()` gates DMA use on transfer length and bus width; `dw_spi_dma_transfer_all()` vs `dw_spi_dma_transfer_one()` choose full-SG vs chunked SG handling.
- Dependencies: Linux DMAEngine APIs, PCI helpers for Medfield, completions, scatterlists, SPI delays, and DW core helpers/register macros from `spi-dw.h`.
- Integration role: installed through `dw_spi_dma_setup_mfld()` / `dw_spi_dma_setup_generic()`, which populate `dws->dma_ops`; higher-level DW SPI code then calls these ops for init, eligibility, transfer, and abort.
- Risks: completion is signaled either by IRQ path (`dw_spi_dma_transfer_handler`) or DMA callbacks depending on phase; misordered Rx/Tx startup can overflow Rx FIFO, which is why Rx is issued first and SG fallback exists; timeout logic depends on `effective_speed_hz` and controller status polling after DMA completion.
- Study notes: the SG workaround is the core subtlety here: if DMA hardware cannot traverse both SG lists in hardware, the driver slices both lists into synchronized one-entry transfers to prevent Tx from outrunning Rx.
