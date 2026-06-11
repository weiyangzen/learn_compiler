# Research: sources/bpf-next/drivers/spi/spi-microchip-core-spi.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-microchip-core-spi.c`
Newer Microchip CoreSPI controller driver for Motorola mode only, configured heavily from DT (`protocol-configuration`, fixed motorola mode, `frame-size`, `fifo-depth`, `ssel-active`) and implemented with synchronous FIFO write/read loops plus error IRQ handling. Its integration role is plain `spi_controller` service for the configurable IP block; study `mchp_corespi_setup()` and the DT checks first, and note the visible mismatch that the driver advertises `SPI_BPW_RANGE_MASK(4, 32)` but the probe explicitly only accepts 8-bit frame size and the transfer path is byte-oriented.
