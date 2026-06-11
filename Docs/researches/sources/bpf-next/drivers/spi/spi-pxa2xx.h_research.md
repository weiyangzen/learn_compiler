# Research: sources/bpf-next/drivers/spi/spi-pxa2xx.h

Source group: `group-003308-f7b5f83a18d3`
Grouped report: `Docs/researches/groups/group-003308-f7b5f83a18d3_research.md`

## `sources/bpf-next/drivers/spi/spi-pxa2xx.h`
- Purpose: shared public header for the PXA2xx SPI core, glue drivers, and DMA helper.
- Important symbols/configuration: `struct pxa2xx_spi_controller` carries chip-select count, DMA enable/burst/filter/params, target-mode flag, and an embedded `ssp_device` for non-PXA users. `struct driver_data` is the core runtime object used across the main driver and DMA helper.
- Inline helpers: `pxa2xx_spi_read/write()` wrap `pxa_ssp_*_reg`; `pxa25x_ssp_comp()` groups classic-layout controllers; `clear_SSCR1_bits()`, `read_SSSR_bits()`, and `write_SSSR_CS()` centralize common register access and preserve CE4100/Quark alt-frame bits.
- Constants/ABI-relevant values: `DMA_ALIGNMENT` is 8, `MAX_DMA_LEN` is `SZ_64K`, and `DEFAULT_DMA_CR1` enables TX/RX service requests plus `TRAIL`.
- Integration role: declares exported core entry points (`pxa2xx_spi_probe/remove`), PM ops (`pxa2xx_spi_pm_ops`), and DMA helper functions. PCI/platform glue files depend on this header to populate the controller descriptor correctly.
- Risks/study notes: `driver_data` fields define the contract between `spi-pxa2xx.c` and `spi-pxa2xx-dma.c`; understanding their lifecycle is key before modifying either file.
