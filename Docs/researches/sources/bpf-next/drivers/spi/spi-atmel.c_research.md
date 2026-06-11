# Research: sources/bpf-next/drivers/spi/spi-atmel.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-atmel.c`
- Purpose: full-featured Atmel AT32/AT91 SPI controller driver supporting multiple controller generations, PIO, FIFO PIO, PDC, DMAEngine, GPIO CS workarounds, runtime PM, and per-device CSR configuration.
- Important symbols: `struct atmel_spi` is the large controller state; `struct atmel_spi_device` stores per-slave CSR; capability detection happens in `atmel_get_caps()`. Transfer engines are `atmel_spi_next_xfer_pio()`, `atmel_spi_pdc_next_xfer()`, and `atmel_spi_next_xfer_dma_submit()`, all driven by `atmel_spi_one_transfer()`. CS handling is split across `cs_activate()`, `cs_deactivate()`, and dummy-clock workaround `atmel_spi_send_dummy()`.
- Configuration details: mode bits are `SPI_CPOL | SPI_CPHA | SPI_CS_HIGH`; BPW range is 8..16; optional FIFO size comes from DT property `atmel,fifo-size`; DMA vs PDC vs PIO depends on hardware version and channel availability; runtime PM autosuspend is set to 2s.
- Dependencies/integration: depends on MMIO, IRQ, mandatory `"spi_clk"`, optional `"spi_gclk"`, optional DMA channels `"tx"`/`"rx"`, pinctrl PM states, and SPI core hooks `setup`, `transfer_one`, `set_cs`, `can_dma`, `cleanup`.
- Risks: code has substantial generation-specific branching and several workaround paths; GPIO CS support depends on reserving a “native CS for GPIO” and older silicon has special limitations; DMA/PDC timeout and overrun cleanup paths are intricate and easy to regress.
- Study notes: this file is the richest example of a mature Linux SPI master: version probing, transport selection, per-transfer speed programming, FIFO-aware PIO, DMA/PDC chunking, and careful CS/polarity handling for legacy hardware quirks.
