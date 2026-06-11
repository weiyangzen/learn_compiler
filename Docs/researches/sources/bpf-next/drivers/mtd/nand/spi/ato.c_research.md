# Research: sources/bpf-next/drivers/mtd/nand/spi/ato.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/ato.c`
- Purpose/integration: ATO vendor table for ID `0x9b`; defines simple quad-capable read/write/update variants, `ato25d1ga_ooblayout`, and one chip `ATO25D1GA`.
- Dependencies/risks/study: no vendor ECC status decoder is provided, so core fallback status interpretation applies; OOB is hard-sliced into four 16-byte sections with first byte reserved for BBM.
