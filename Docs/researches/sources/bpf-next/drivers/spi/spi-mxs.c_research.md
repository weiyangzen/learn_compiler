# Research: sources/bpf-next/drivers/spi/spi-mxs.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mxs.c`

- Purpose: Freescale MXS/i.MX23/i.MX28 SSP-based SPI host driver with mixed PIO/DMA data paths.
- Important symbols/configuration: `struct mxs_spi` wraps `struct mxs_ssp`, completion, and requested SCK rate; small transfers use `mxs_spi_txrx_pio()`, larger ones use `mxs_spi_txrx_dma()`; chip select encoding is done through SSP CTRL0 bits rather than a dedicated CS register.
- Dependencies: MXS/STMP SSP support, DMAengine plus MXS DMA flags, runtime PM, pinctrl, tracepoints, DT compatibles for `fsl,imx23-spi` / `fsl,imx28-spi`.
- Integration role: probe allocates a half-duplex SPI controller, requests one RX/TX DMA channel, resets the block, and registers `transfer_one_message()`; runtime/system PM mostly handle clocks and pinctrl state.
- Risks: DMA setup is nontrivial, especially for vmalloc’d buffers split by `PAGE_SIZE` and normal buffers split by `SG_MAXLEN`; error handling resets the SSP block after failures; only 8-bit words are exposed; transfer code toggles DMA enable and CS behavior dynamically per transfer.
- Study notes: the practical flow is `mxs_spi_transfer_one()` -> `mxs_spi_setup_transfer()` -> PIO/DMA helper. The PIO/DMA threshold (`len < 32`) is an empirical tuning choice documented in comments.
