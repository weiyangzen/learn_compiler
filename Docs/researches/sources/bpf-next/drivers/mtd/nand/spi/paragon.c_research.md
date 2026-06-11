# Research: sources/bpf-next/drivers/mtd/nand/spi/paragon.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/paragon.c`
- Purpose/integration: Paragon table using manufacturer ID `0xa1`, custom ECC bitmask decode for `PN26G0XA`, unusual OOB free/ecc split, and two chip descriptors `PN26G01A`/`PN26G02A`.
- Dependencies/risks/study: shares manufacturer byte with FMSH, so correct detection depends on deeper ID matching; OOB layout reserves a 4-byte BBM plus extra user bytes and exposes a fifth free section covering bytes `64..127`.
