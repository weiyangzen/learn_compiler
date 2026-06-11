# Research: sources/bpf-next/drivers/spi/spi-loongson-core.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-loongson-core.c`
Reusable Loongson SPI core implementation that exports `loongson_spi_init_controller()` and PM ops, handling register I/O, chip select, clock divider programming, message prepare/unprepare, and byte-wise polling transfers. It is the shared backend for both platform and PCI frontends; study `loongson_spi_update_state()` and the suspend/resume register save set, and note the visible cache-state risk that `loongson_spi_set_mode()` does `loongson_spi->mode |= spi->mode`, which can preserve stale mode bits across reconfiguration.
