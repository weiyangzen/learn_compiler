# Research: sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/bcm47xxnflash.h

Source group: `group-002336-5e09ee3015fa`
Grouped report: `Docs/researches/groups/group-002336-5e09ee3015fa_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/bcm47xxnflash/bcm47xxnflash.h`
- Purpose: shared private header for the BCM47xx NAND driver.
- Important symbols: `struct bcm47xxnflash` stores the BCMA ChipCommon pointer, embedded `nand_chip`, current command/page/column state, and a small `id_data` cache for nonstandard READID handling.
- Dependencies: BCMA ChipCommon structures plus NAND/MTD core types.
- Integration role: consumed by `main.c` and `ops_bcm4706.c`; exposes `bcm47xxnflash_ops_bcm4706_init()`.
- Study notes: stateful fields (`curr_command`, `curr_page_addr`, `curr_column`) are central because this driver implements the legacy NAND callbacks rather than `exec_op`.
