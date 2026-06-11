# Research: sources/bpf-next/include/linux/platform_data/mtd-nand-pxa3xx.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mtd-nand-pxa3xx.h`
Purpose: PXA3xx NAND platform data. Key symbols: `struct pxa3xx_nand_platform_data { keep_config, flash_bbt, ecc_strength, ecc_step_size, *parts, nr_parts }` and `pxa3xx_set_nand_info()`. Integration role is carrying legacy partitioning and ECC policy into the NAND driver. Risks/study: comments note platform-data users historically assume one chip-select only.
