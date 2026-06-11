# Research: sources/bpf-next/include/linux/spi/spi_bitbang.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/spi/spi_bitbang.h`
Support layer for software/bitbanged SPI controllers. `struct spi_bitbang` stores controller hooks for per-transfer setup, chip select toggling, line direction, word-level shift functions indexed by mode, and optional transfer-buffer/DMA handling; helpers start/init/stop the queue and provide default setup paths. Integration role is to let simple GPIO or custom shift-register drivers plug into the generic SPI core with minimal boilerplate. Risk/study note: correctness depends on mode-indexed `txrx_word[]` behavior and chip-select discipline, since timing is entirely software-driven.
