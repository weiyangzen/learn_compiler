# Research: sources/bpf-next/drivers/spi/spi-rockchip.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-rockchip.c`

- Purpose: full Rockchip SPI controller driver for generic SPI traffic, supporting host and target modes, IRQ/PIO and DMA paths.
- Important symbols/configuration: large CTRLR0 bitfield model (`CR0_*`), FIFO/IRQ/DMA registers, version IDs `ROCKCHIP_SPI_VER2_TYPE1/TYPE2`, transfer cap `ROCKCHIP_SPI_MAX_TRANLEN`, autosuspend `ROCKCHIP_AUTOSUSPEND_TIMEOUT`, runtime state in `struct rockchip_spi`.
- Core flow: `rockchip_spi_transfer_one()` validates transfer, chooses word size and DMA usage, programs hardware with `rockchip_spi_config()`, then starts either IRQ-driven PIO (`rockchip_spi_prepare_irq()`) or DMA (`rockchip_spi_prepare_dma()`).
- Dependencies/integration: SPI core `transfer_one`, `set_cs`, `setup`, `handle_err`; DMAEngine slave SG APIs; runtime PM around CS assertion; OF properties like `spi-slave`, `num-cs`, `rx-sample-delay-ns`.
- Integration role: exposes native CS/GPIO-CS hybrid behavior, target abort support on capable hardware, optional active-high native CS for version-2 type-2 blocks, and per-transfer speed/bpw programming.
- Risks: DMA path assumes both DMA channels exist before enabling `can_dma`; target abort handling rewrites `xfer->len` to the received byte count, which consumers must tolerate; `rockchip_spi_set_cs()` uses runtime PM refcounting on CS edges, so mismatched CS sequencing would be sensitive.
- Study notes: key distinction from the SFC driver is that this is generic SPI, not SPI-mem-only; also note how RX threshold programming is shaped around hardware’s inability to change thresholds while enabled.
