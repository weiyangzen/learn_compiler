# Research: sources/bpf-next/fs/ntfs/lcnalloc.c

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/lcnalloc.c`
- Purpose: implements cluster allocation/freeing against the NTFS volume bitmap, including zone-aware placement, rollback on failure, and discard after free.
- Important symbols: `ntfs_cluster_alloc()` is the core allocator. It scans the LCN bitmap with MFT/data-zone policy, uses `max_empty_bit_range()` to find zero runs inside a mapped bitmap page, builds a `runlist_element` array, updates zone cursors (`mft_zone_pos`, `data1_zone_pos`, `data2_zone_pos`), and rolls back partial allocations via `ntfs_cluster_free_from_rl_nolock()`. `__ntfs_cluster_free()` frees clusters from a runlist slice and optionally issues discard.
- Dependencies: bitmap helpers, runlist helpers, NTFS volume state/flags, block discard APIs, folio/page-cache access.
- Integration role: storage-space manager for non-resident attributes and metadata growth; higher-level attribute expansion/mapping code depends on its runlist output and free-cluster accounting.
- Risks: very stateful control flow with multiple zones, passes, rollback, and bitmap-page lifetime management; easy place for leaks or accounting bugs. `dirty_clusters` interaction affects admission control. Allocation correctness depends on consistent bitmap/zone cursor updates and proper runlist terminator semantics (`LCN_ENOENT` vs `LCN_RL_NOT_MAPPED`).
- Study notes: understand the three search zones and why MFT-zone shrinking is the final fallback for data allocations. Also note the allocator opportunistically coalesces adjacent LCNs while building the returned runlist.
