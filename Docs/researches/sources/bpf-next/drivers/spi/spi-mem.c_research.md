# Research: sources/bpf-next/drivers/spi/spi-mem.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-mem.c`
Core SPI-memory framework shared by flash/EEPROM-like drivers: capability validation, DMA mapping helpers, controller fast paths through `mem_ops`, generic fallback via `spi_sync()`, direct-map descriptors, status polling, statistics, and SPI-mem driver registration shims. Study `spi_mem_exec_op()` and `spi_mem_dirmap_*()` first because they define the controller/upper-layer contract; notable constraints are DMA-able data buffers only, explicit stack-buffer rejection, extra locking/runtime-PM in `spi_mem_access_start/end()`, and bypass of controller `mem_ops` fast paths when CS is GPIO-controlled.
