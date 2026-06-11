# Research: sources/bpf-next/include/linux/platform_data/mtd-orion_nand.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/mtd-orion_nand.h`
Purpose: Orion bus-attached NAND board data. Key symbols: `struct orion_nand_data { *parts, nr_parts, ale, cle, width, chip_delay }`. Integration role is mapping NAND control lines to address bits and setting partition/topology info. Risks/study: ALE/CLE line numbers are hardware-specific and essential to correct access.
