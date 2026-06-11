# Research: sources/bpf-next/drivers/mtd/nand/spi/fmsh.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/fmsh.c`
- Purpose/integration: Fudan Micro (`0xA1`) table with two chips, one simple no-visible-ECC layout (`FM25S01A`) and one custom ECC/OOB/status mapping (`FM25S01BI3`).
- Dependencies/risks/study: same manufacturer ID is also used by `paragon.c`, so matching relies on post-ID device table checks rather than unique manufacturer byte alone; `fm25s01bi3_ecc_get_status()` compresses ranges to upper bounds.
