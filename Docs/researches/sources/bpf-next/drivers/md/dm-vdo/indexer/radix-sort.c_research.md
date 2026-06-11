# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/radix-sort.c

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/radix-sort.c`
- Purpose: reusable in-place American Flag radix sorter for fixed-length byte keys, with insertion-sort fallback for small partitions.
- Dependencies and integration: only needs allocation and `memcmp`; main API is `uds_make_radix_sorter()`, `uds_radix_sort()`, `uds_free_radix_sorter()`. Internal machinery is `histogram`, `task`, explicit task stack, and pile boundaries.
- Risks/study notes: sort is unstable by design; stack capacity is computed from `count / INSERTION_SORT_THRESHOLD`, so oversubdivision is guarded by `UDS_BAD_STATE`. The algorithm intentionally relies on `bins` memory being cleared during processing rather than zeroed up front, which is worth noting when auditing modifications.
