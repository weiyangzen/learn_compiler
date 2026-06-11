# Research: sources/bpf-next/drivers/mtd/spi-nor/Makefile

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/Makefile`
Purpose: build manifest for the SPI NOR core and manufacturer/controller objects. Important contents: `spi-nor-objs` groups core support (`core.o`, `sfdp.o`, `swp.o`, `otp.o`, `sysfs.o`) plus vendor tables, optional `debugfs.o`, `obj-$(CONFIG_MTD_SPI_NOR) += spi-nor.o`, and recursive `controllers/`. Integration role: determines which vendor backends are always built into the SPI NOR module.
