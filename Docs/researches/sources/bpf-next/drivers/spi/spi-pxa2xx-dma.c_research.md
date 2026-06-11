# Research: sources/bpf-next/drivers/spi/spi-pxa2xx-dma.c

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-pxa2xx-dma.c`
- Purpose: DMA helper layer for the PXA2xx SPI core driver. It isolates DMA descriptor preparation, start/stop, setup, and completion/error race handling.
- Important symbols/configuration: central type is `struct driver_data` from `spi-pxa2xx.h`. DMA bus width is chosen from `drv_data->n_bytes`; slave addresses point at `SSDR`; burst size comes from `controller_info->dma_burst_size`.
- Transfer lifecycle: `pxa2xx_spi_dma_prepare()` builds TX and RX descriptors with `pxa2xx_spi_dma_prepare_one()`, sets the RX callback, and submits both. `pxa2xx_spi_dma_start()` issues both channels and sets `dma_running`. `pxa2xx_spi_dma_stop()` terminates synchronously.
- Error handling: `pxa2xx_spi_dma_transfer()` is the IRQ-side overrun detector; on `SSSR_ROR` it terminates both channels asynchronously and forces completion with error. `pxa2xx_spi_dma_transfer_complete()` uses `atomic_dec_and_test(&dma_running)` to avoid double `spi_finalize_current_transfer()` when DMA completion races with IRQ error handling.
- Integration role: `pxa2xx_spi_dma_setup()` requests `controller->dma_tx`/`dma_rx` via `dma_request_slave_channel_compat()` using controller-specific filter/params; `pxa2xx_spi_dma_release()` is symmetric teardown.
- Risks/study notes: DMA depends on scatterlists already attached to `spi_transfer` by the SPI core. The race commentary around ROR and callback completion is important for understanding why `dma_running` is atomic rather than boolean.
