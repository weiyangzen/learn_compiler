# Research: sources/bpf-next/drivers/mtd/parsers/bcm63xxpart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/bcm63xxpart.c`
Purpose: simple BCM63xx CFE partition parser for NOR flashes, deriving `CFE`, `nvram`, and a global `linux` partition from NVRAM metadata. Important pieces: `bcm63xx_detect_cfe()`, `bcm63xx_read_nvram()`, `bcm63xx_parse_cfe_nor_partitions()`, `bcm63xx_cfe_part_types[] = { "bcm963xx-imagetag" }`. Dependencies/integration: relies on `bcm963xx_nvram` layout/checksum helpers, MIPS CFE detection via `fw_arg3 == CFE_EPTSEAL`, OF match `"brcm,bcm963xx-cfe-nor-partitions"`, and hands the `linux` partition to the imagetag parser. Risks/study notes: NAND is explicitly unsupported, checksum failure only warns, `psi_size` drives NVRAM size/alignment, and allocation uses a fixed `nrparts = 3` model.
