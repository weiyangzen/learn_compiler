# Research: sources/bpf-next/drivers/spi/spi-imx.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-imx.c`
- Purpose: large multi-generation Freescale/NXP i.MX SPI driver covering CSPI/ECSPI variants, host/target mode, polling/PIO/DMA, dynamic burst sizing, and per-SoC register layouts.
- Important symbols/config: `struct spi_imx_devtype_data` abstracts SoC-specific operations; `struct spi_imx_data` carries live transfer state, DMA packaging, target-mode flags, and chosen tx/rx accessors. Key paths are `spi_imx_setupxfer()`, `spi_imx_transfer_one()`, `spi_imx_poll_transfer()`, `spi_imx_pio_transfer()`, and the large DMA pipeline (`spi_imx_dma_data_prepare()`, `spi_imx_dma_submit()`, `spi_imx_dma_transfer()`).
- Dependencies/integration: ties into device tree compat tables, runtime PM, pinctrl sleep/default states, SDMA, and SPI controller features like GPIO SS, `SPI_CS_WORD`, `SPI_READY`, target abort, and per-transfer word delays.
- Risks: complexity is high: endian-swapped FIFO packing, dynamic burst vs fixed word delay modes, two-package DMA splitting for >512-byte ECSPI bursts, target-mode hardware quirks, and DMA fallback paths all interact. Several behaviors are variant-specific and controlled indirectly by `devtype_data`.
- Study notes: this file is effectively a framework for i.MX SPI generations. Read via `devtype_data` first, then the common transfer engine, then the DMA helpers.
