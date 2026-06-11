# Research: sources/bpf-next/include/linux/mtd/mtd.h

Source group: `group-003789-84340f55f6a9`
Grouped report: `Docs/researches/groups/group-003789-84340f55f6a9_research.md`

## `sources/bpf-next/include/linux/mtd/mtd.h`
- Purpose: central MTD API and object model shared by all memory-technology devices.
- Key symbols: `struct mtd_info` with geometry, OOB, pairing, operation callbacks, device/partition/master state; helper structs for erase/OOB/pairing; public wrappers like `mtd_read()`, `mtd_write()`, `mtd_erase()`, partition registration APIs, and many inline helpers.
- Dependencies/integration: everything in this subsystem hangs off `mtd_info`; device drivers fill low-level hooks, while users and filesystems consume the wrapper APIs. Risk/study notes: many helpers redirect to the master device for partitions, so offset translation via `mtd_get_master_ofs()` is a major semantic rule; OOB/pairing/layout hooks are optional but shape higher-level behavior.
