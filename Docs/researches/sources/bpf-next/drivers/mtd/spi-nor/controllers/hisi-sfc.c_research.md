# Research: sources/bpf-next/drivers/mtd/spi-nor/controllers/hisi-sfc.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/controllers/hisi-sfc.c`
Purpose: HiSilicon FMC/SFC controller driver implementing `spi_nor_controller_ops` with register/DMA-based SPI NOR access and per-chipselect registration. Important symbols: large register map, `hifmc_host`/`hifmc_priv`, `hisi_spi_nor_dma_transfer()`, `hisi_spi_nor_{read,write}_reg()`, `hisi_spi_nor_{read,write}()`, and child-flash registration through `spi_nor_scan()`. Dependencies/integration: platform driver for `"hisilicon,fmc-spi-nor"`, DMA-coherent buffer, clock control in prepare/unprepare, child DT nodes providing `reg` and `spi-max-frequency`, and MTD registration per discovered flash. Risks/study notes: DMA transfer size is capped at 4096 bytes per chunk, only a limited set of read protocols is advertised, driver assumes up to two chip selects, and controller access is serialized with a host mutex.
