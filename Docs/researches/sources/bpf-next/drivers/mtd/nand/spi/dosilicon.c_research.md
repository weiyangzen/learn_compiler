# Research: sources/bpf-next/drivers/mtd/nand/spi/dosilicon.c

Source group: `group-002345-dcdda060a803`
Grouped report: `Docs/researches/groups/group-002345-dcdda060a803_research.md`

## `sources/bpf-next/drivers/mtd/nand/spi/dosilicon.c`
- Purpose/integration: Dosilicon support for manufacturer `0xE5`; defines common x1/x2/x4 cache op variants, `ds35xx_ooblayout`, and two chip descriptors `DS35Q1GA`/`DS35M1GA`.
- Dependencies/risks/study: no custom ECC status reader, so the core uses generic status semantics; layout reserves only 2 BBM bytes in section 0 and assumes four fixed 16-byte OOB slices.
