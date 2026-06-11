# Research: sources/bpf-next/drivers/mtd/spi-nor/controllers/nxp-spifi.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/spi-nor/controllers/nxp-spifi.c`
Purpose: NXP SPIFI controller driver supporting command mode for register/write/erase operations and memory-mapped mode for reads. Important symbols: SPIFI register macros, `nxp_spifi` state with `memory_mode`/`mcmd`, mode switches `nxp_spifi_set_memory_mode_{on,off}()`, controller ops, and `nxp_spifi_setup_memory_cmd()`. Dependencies/integration: platform driver for `"nxp,lpc1773-spifi"`, two clocks (`spifi`, `reg`), one flash child node, `spi_nor_scan()`, and direct MTD registration. Risks/study notes: memory mode only supports a subset of read protocols, a dummy RDID workaround is required after hard reset, only SPI modes 0 and 3 are supported, and write/erase/read paths must explicitly toggle memory vs command mode.
