# Research: sources/bpf-next/drivers/mtd/spi-nor/controllers/Makefile

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/controllers/Makefile`
Purpose: build manifest for SPI NOR controller drivers. Important contents: `obj-$(CONFIG_SPI_HISI_SFC) += hisi-sfc.o` and `obj-$(CONFIG_SPI_NXP_SPIFI) += nxp-spifi.o`. Integration role: simple mapping from Kconfig selections to driver objects.
