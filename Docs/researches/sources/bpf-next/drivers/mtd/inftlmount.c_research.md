# Research: sources/bpf-next/drivers/mtd/inftlmount.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/inftlmount.c`
- Mount/recovery side of INFTL: `find_boot_record()` locates the BNAND media header, parses partition metadata, allocates `PUtable`/`VUtable`, and seeds block state; `INFTL_mount()` then performs a 3-pass scan/rebuild/format cycle; `INFTL_formatblock()` erases a unit and re-establishes the erase mark.
- Dependencies are `inftlcore.c` OOB helpers and the MTD erase/read/badblock API. Study the three passes carefully: pass 1 reconstructs chains, pass 2 fixes ANAC-based loop issues, pass 3 formats unexplored blocks; visible risks are expensive full-block verification after erase, silent quick-mount cleanup erase, and a likely bug in pass 2 where `format_chain(s, first_block)` uses `first_block` from an earlier loop rather than the current `logical_block` chain head.
