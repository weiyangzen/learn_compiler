# Research: sources/bpf-next/drivers/spi/Kconfig

Source group: `group-003299-09f5f6559989`
Grouped report: `Docs/researches/groups/group-003299-09f5f6559989_research.md`

## `sources/bpf-next/drivers/spi/Kconfig`
- Purpose: top-level SPI subsystem configuration, defining the SPI core, optional subfeatures (`SPI_MEM`, `SPI_OFFLOAD`, `SPI_SLAVE`), and the driver matrix for controllers and protocol helpers.
- Important symbols: `SPI` gates the subsystem; `SPI_MASTER` defaults to `SPI`; `SPI_MEM` enables spi-mem controller support; `SPI_DYNAMIC` derives from `ACPI || OF_DYNAMIC || SPI_SLAVE`.
- Build/config dependencies: individual drivers mostly depend on platform arches, `OF`, `PCI`, `HAS_IOMEM`, DMA, or subsystem helpers, and many `select` common helpers like `SPI_BITBANG`, `REGMAP`, `REGMAP_MMIO`.
- Integration role: source of truth for which object files may be built, and for feature capability layering such as generic SPI vs memory-only controllers.
- Risks: help text and dependency wiring must match driver behavior; incorrect `select`/`depends on` relationships can silently create impossible builds or missing runtime prerequisites.
- Study notes: many controllers are explicitly “spi-mem only” and do not support generic SPI messages; several families split core/common symbols from bus bindings (`SPI_DESIGNWARE`, `SPI_ALTERA_CORE`, `SPI_INTEL`).
