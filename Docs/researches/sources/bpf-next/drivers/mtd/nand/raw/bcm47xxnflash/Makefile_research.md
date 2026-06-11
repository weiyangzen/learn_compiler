# Research: sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/Makefile

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/Makefile`
- Purpose: builds the legacy BCM47xx BCMA NAND driver as `bcm47xxnflash.o`.
- Important configuration: always links `main.o` and `ops_bcm4706.o`; module is enabled by `CONFIG_MTD_NAND_BCM47XXNFLASH`.
- Integration role: separates generic probe/registration (`main.o`) from BCM4706-specific controller operations.
- Study notes: no support for alternate chip variants in this Makefile; hardware specialization is handled in source.
