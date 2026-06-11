# Research: sources/bpf-next/drivers/mtd/nand/spi/Makefile

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/Makefile`
- Purpose/integration: builds `spinand.o` from `core.o`, `otp.o`, and all listed manufacturer description files when `CONFIG_MTD_SPI_NAND` is enabled.
- Dependencies/risks/study: manufacturer support is compile-time aggregated here; adding a vendor file requires both a table symbol consumed by `core.c` and an entry in this object list.
