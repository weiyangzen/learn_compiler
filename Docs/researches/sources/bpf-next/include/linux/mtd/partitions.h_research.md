# Research: sources/bpf-next/include/linux/mtd/partitions.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/partitions.h`
- Purpose: MTD partitioning API and parser registration interface.
- Key symbols: `struct mtd_partition`, special offset/size sentinels (`MTDPART_OFS_*`, `MTDPART_SIZ_FULL`), parser data/container structs, parser registration macros, add/del partition APIs.
- Dependencies/integration: used by masters and parsers to create static or discovered sub-partitions. Risk/study notes: writable partitions must be eraseblock-aligned per the comment; parser cleanup ownership is explicit via `cleanup()`.
