# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/radix-sort.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/radix-sort.h`
- Purpose: small interface for the reusable radix-sort helper.
- Important symbols: opaque `struct radix_sorter` and the make/sort/free API, with the algorithm described as 8-bit American Flag sort.
- Integration/risk: callers must size the sorter for the maximum future `count`; `uds_radix_sort()` rejects larger counts.
