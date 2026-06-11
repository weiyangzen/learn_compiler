# Research: sources/bpf-next/drivers/spi/spi-s3c64xx.c

Source group: `group-003309-ca3047f89a7a`
Grouped report: `Docs/researches/groups/group-003309-ca3047f89a7a_research.md`

## `sources/bpf-next/drivers/spi/spi-s3c64xx.c`

- Purpose: Samsung/Exynos S3C64XX-family SPI controller driver with polling, IRQ-assisted PIO, and DMA, heavily parameterized by SoC-specific port config.
- Important symbols/configuration: large register model; `struct s3c64xx_spi_port_config` carries FIFO masks/depth, clocking quirks, loopback and 32-bit-I/O capabilities; runtime state in `struct s3c64xx_spi_driver_data`.
- Core flow: probe derives port config and FIFO characteristics, prepares clocks/PM/IRQ; `s3c64xx_spi_transfer_one()` reconfigures bpw/speed as needed, then picks DMA or segmented PIO/IRQ mode, waits for completion, and flushes FIFOs.
- Dependencies/integration: SPI core prepare/unprepare transfer hardware hooks, DMAEngine, runtime/system PM, DT parsing for `samsung,spi-src-clk`, `num-cs`, `fifo-depth`, per-device controller-data child node for feedback delay.
- Integration role: broad SoC coverage via config tables like `exynos850_spi_port_config`, `gs101_spi_port_config`; native CS behavior changes with `S3C64XX_SPI_QUIRK_CS_AUTO`; `clk_from_cmu` variants retune parent clocks instead of internal prescalers.
- Risks: transfer path temporarily mutates `xfer->len`/buffers for chunking and later restores them; DMA error path still uses deprecated `dmaengine_terminate_all`; PIO receive waits on FIFO fill assumptions that vary by FIFO depth and trigger configuration.
- Study notes: separate the static SoC config tables from the generic transfer engine. The table-driven differences explain most of the branching later in the file.
