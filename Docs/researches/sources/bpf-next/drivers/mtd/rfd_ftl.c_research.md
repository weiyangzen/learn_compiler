# Research: sources/bpf-next/drivers/mtd/rfd_ftl.c

Source group: `group-002346-d18be541457b`
Grouped report: `Docs/researches/groups/group-002346-d18be541457b_research.md`

## `sources/bpf-next/drivers/mtd/rfd_ftl.c`
Purpose: block translation layer for General Software Resident Flash Disk, exposing flash as a sector device through `mtd_blktrans`. Important symbols: RFD header constants, `struct partition`, `scan_header()`, `build_block_map()`, reclaim/erase/write path (`reclaim_block()`, `do_writesect()`, `mark_sector_deleted()`), and exported ops `rfd_ftl_tr`. Dependencies/integration: attaches only to NOR/RAM MTDs, uses erase units as blocks, manages a logical-sector map in RAM, and registers via `module_mtd_blktrans()`. Risks/study notes: heavy statefulness with reclaim heuristics, read-only fallback on map errors or no reserved block, many metadata writes are single-point-of-failure, and on-media consistency depends on the block header map semantics.
