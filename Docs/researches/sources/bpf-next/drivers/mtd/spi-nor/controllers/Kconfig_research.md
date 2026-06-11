# Research: sources/bpf-next/drivers/mtd/spi-nor/controllers/Kconfig

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/controllers/Kconfig`
Purpose: controller-driver Kconfig entries for HiSilicon SFC and NXP SPIFI. Important configuration: `SPI_HISI_SFC` and `SPI_NXP_SPIFI`, each gated by architecture/`COMPILE_TEST` and `HAS_IOMEM`. Integration role: sourced from the parent SPI NOR Kconfig and controls controller object inclusion.
