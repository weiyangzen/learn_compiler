# Research: sources/bpf-next/drivers/spi/Makefile

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/Makefile`
- Purpose: maps `CONFIG_*` symbols to SPI core objects and controller/protocol driver objects.
- Important symbols: core objects `spi.o`, `spi-mem.o`, `spi-mux.o`, `spi-offload.o`; composite objects like `spi-dw-y`, `spi-octeon-objs`, `spi-thunderx-objs`, `spi-pxa2xx-core-y`.
- Dependencies: tightly coupled to `drivers/spi/Kconfig`; every `obj-$(CONFIG_...)` entry assumes the matching config symbol exists and the referenced source file is present.
- Integration role: final linkage layer for the SPI subtree; determines whether support is built-in, modular, or omitted.
- Risks: config/file drift is easy here, especially for new drivers; some entries are multi-object aggregations and need consistent symbol naming across source and Kconfig.
- Study notes: `CONFIG_SPI_AMD` builds both `spi-amd.o` and `spi-amd-pci.o`, implying shared core logic plus a PCI transport shim.
