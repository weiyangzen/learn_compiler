# Research: sources/bpf-next/drivers/spi/spi-ep93xx.c

Source group: `group-003303-1a56dfe601f2`
Grouped report: `Docs/researches/groups/group-003303-1a56dfe601f2_research.md`

## `sources/bpf-next/drivers/spi/spi-ep93xx.c`
- Purpose: SPI controller driver for Cirrus EP93xx, with interrupt-driven PIO for small transfers and DMAEngine support for larger ones.
- Important symbols: `struct ep93xx_spi` tracks FIFO/DMA state; `ep93xx_spi_calc_divisors()` computes clock divisors; `ep93xx_spi_read_write()` is the core FIFO pump; `ep93xx_spi_dma_prepare()` builds SG tables, including zero-page substitution for missing buffers.
- Dependencies: platform resources, clk, DMAEngine, scatterlists, SPI controller callbacks.
- Integration role: standalone SPI master driver using `prepare_transfer_hardware`, `prepare_message`, `transfer_one`, and optional DMA channels `"rx"`/`"tx"`.
- Risks: DMA path depends on splitting transfers into `PAGE_SIZE` SG chunks because only one `zeropage` buffer exists for dummy RX/TX; if DMA setup fails it falls back to PIO. FIFO level is tracked in software to avoid RX overruns.
- Study notes: the IRQ handler aborts immediately on receive overrun, while normal completion is finalized through `spi_finalize_current_transfer()`. `bits_per_word > 8` is handled as 16-bit accesses only.
