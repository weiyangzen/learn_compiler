# Research: sources/bpf-next/drivers/spi/spi-altera-platform.c

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/spi-altera-platform.c`
- Purpose: platform-device wrapper for Altera SPI, supporting both standalone MMIO controllers and “subdevice” mode using a parent regmap plus register offset.
- Important symbols: `enum altera_spi_type`, `spi_altera_config`, `altera_spi_probe()`, OF match table, and platform IDs.
- Dependencies: platform resources, optional platform data `struct altera_spi_platform_data`, optional IRQ, and Altera SPI core exports.
- Integration role: binds hardware resources, initializes the common Altera SPI host, and optionally instantiates board-defined child SPI devices from platform data.
- Risks: this file still uses raw `spi_alloc_host()`/`spi_controller_put()` instead of devm host allocation; probe mixes legacy platform-data and OF paths. Subdevice mode depends on parent regmap availability and optional `IORESOURCE_REG`.
- Study notes: default capabilities without platform data are broad (`16` CS, BPW `1..16`, `SPI_CS_HIGH`), so real platforms should provide tighter data where needed.
