# Research: sources/bpf-next/drivers/mtd/nand/raw/ingenic/Makefile

Source group: `group-002339-715de8a425ee`
Grouped report: `Docs/researches/groups/group-002339-715de8a425ee_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/ingenic/Makefile`
- Purpose: build wiring for the Ingenic NAND/ECC subtree.
- Important symbols: `ingenic_nand.o` is composed from `ingenic_nand_drv.o` and conditionally `ingenic_ecc.o`; SoC-specific ECC providers are separate modules/objects.
- Dependencies/integration: `CONFIG_MTD_NAND_INGENIC_ECC` controls whether the common ECC abstraction is linked into the main NAND driver; the standalone ECC engines are built independently from their own configs.
- Risks: none in logic, but this file shows the architecture clearly: one NAND front-end plus pluggable ECC backends.
- Study notes: useful for understanding symbol ownership before reading call paths in the C files.
