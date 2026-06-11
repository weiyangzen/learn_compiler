# Research: sources/bpf-next/drivers/mtd/spi-nor/Kconfig

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/Kconfig`
Purpose: top-level Kconfig for SPI NOR support and boot-time software write-protection policy. Important configuration: `MTD_SPI_NOR`, `MTD_SPI_NOR_USE_4K_SECTORS`, and the `choice` among `MTD_SPI_NOR_SWP_DISABLE`, `..._DISABLE_ON_VOLATILE`, and `..._KEEP`. Integration role: selects `SPI_MEM`, includes controller Kconfig, and directly affects parser compatibility such as `qcomsmempart.c` rejecting 4 KiB NOR erase sectors. Study note: comments explicitly call out UBIFS minimum erase requirements and legacy/unlock behavior tradeoffs.
