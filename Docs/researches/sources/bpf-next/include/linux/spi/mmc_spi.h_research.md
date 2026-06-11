# Research: sources/bpf-next/include/linux/spi/mmc_spi.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/mmc_spi.h`
Glue between the MMC core and SPI-hosted MMC/SD slots. `struct mmc_spi_platform_data` provides slot init/exit callbacks, capability bitmasks, debounce and power-up delays, OCR mask, and a `setpower()` hook; helpers acquire/release this pdata from a `spi_device`. Integration role is board-specific slot management rather than generic SPI transfer logic. Risk is lifecycle coupling: init wires card-detect IRQ behavior, while power and debounce parameters affect card enumeration reliability.
