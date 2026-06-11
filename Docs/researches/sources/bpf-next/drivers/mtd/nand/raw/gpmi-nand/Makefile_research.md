# Research: sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/Makefile

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/gpmi-nand/Makefile`
- Purpose: Kbuild entry for the GPMI NAND driver subtree.
- Important symbols/config: `obj-$(CONFIG_MTD_NAND_GPMI_NAND) += gpmi-nand.o`.
- Integration role: builds the composite `gpmi-nand.o` object when the corresponding Kconfig symbol is enabled.
- Dependencies: normal kernel multi-object build rules; the directory’s other `.c` files are expected to be pulled into `gpmi-nand.o` elsewhere by Kbuild object aggregation.
- Risks/study notes: this file is intentionally minimal; feature gating is entirely through `CONFIG_MTD_NAND_GPMI_NAND`.
