# Research: sources/bpf-next/drivers/spi/spi-loongson-pci.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-loongson-pci.c`
Thin PCI wrapper around the Loongson core: enable device, map BAR0 with `pcim_iomap_region()`, then hand the register base to `loongson_spi_init_controller()`. Its integration role is primarily device-ID binding and PM hookup via `loongson_spi_dev_pm_ops`; study focus is small because almost all behavior lives in `spi-loongson-core.c`.
