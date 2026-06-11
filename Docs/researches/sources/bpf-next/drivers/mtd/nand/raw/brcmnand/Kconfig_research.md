# Research: sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Kconfig

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/brcmnand/Kconfig`
- Purpose: configuration menu for Broadcom BRCMNAND core and its SoC glue drivers.
- Important configuration: `MTD_NAND_BRCMNAND` is the main controller; optional glue drivers cover BCM63xx, BCMA, BCMBCA, BRCMSTB, and iProc variants with platform-specific defaults/dependencies.
- Integration role: core driver can be built independently, while glue modules register the controller on specific bus/SoC environments.
- Study notes: BCMA glue depends on both `BCMA_NFLASH` and `BCMA`; defaults tie several glue drivers to architecture symbols.
