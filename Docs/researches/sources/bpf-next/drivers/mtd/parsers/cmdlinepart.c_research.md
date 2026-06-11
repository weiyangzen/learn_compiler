# Research: sources/bpf-next/drivers/mtd/parsers/cmdlinepart.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/parsers/cmdlinepart.c`
Purpose: parser for `mtdparts=` kernel/module parameter syntax, converting textual partition specs into `struct mtd_partition` arrays. Important symbols: recursive `newpart()`, global linked list `partitions`, `mtdpart_setup_real()`, `parse_cmdline_partitions()`, flags `ro`/`lk`/`slc`, and sentinels `SIZE_REMAINING` and `OFFSET_CONTINUOUS`. Dependencies/integration: kernel boot param `__setup("mtdparts=", ...)`, module param `mtdparts`, parser name `"cmdlinepart"`, `memparse()`, `kmemdup()` for returned arrays. Risks/study notes: global mutable state means one parse populates reusable definitions for all devices, overlapping/out-of-order partitions are allowed by design, and zero-size partitions are removed in place with `memmove()`.
