# Research: sources/bpf-next/drivers/mtd/nand/spi/toshiba.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/toshiba.c`
- Purpose/integration: Toshiba/Kioxia (`0x98`) support for first- and second-generation serial NANDs, with x4 program-load only on newer parts and bitflip count refinement via feature register `0x30`.
- Dependencies/risks/study: status handling treats both generic `STATUS_ECC_HAS_BITFLIPS` and Toshiba-specific `TOSH_STATUS_ECC_HAS_BITFLIPS_T` as “query extra register”; chip table documents a backward-compat split where first-gen parts lack quad program load.
