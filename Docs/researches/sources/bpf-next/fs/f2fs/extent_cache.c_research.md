# Research: sources/bpf-next/fs/f2fs/extent_cache.c

Source group: `group-003577-10a444fc112f`
Grouped report: `Docs/researches/groups/group-003577-10a444fc112f_research.md`

## `sources/bpf-next/fs/f2fs/extent_cache.c`
- Purpose: implements F2FS extent caching for two distinct uses: read mapping cache (`EX_READ`) and block-age cache (`EX_BLOCK_AGE`) used for hot/warm/cold heuristics and allocation decisions.
- Important symbols: `f2fs_lookup_read_extent_cache()`, `f2fs_update_read_extent_cache()`, `f2fs_update_read_extent_cache_range()`, `f2fs_lookup_age_extent_cache()`, `f2fs_update_age_extent_cache()`, `f2fs_destroy_extent_tree()`, `f2fs_shrink_*_extent_tree()`, plus internal tree/node helpers like `__lookup_extent_node_ret()`, `__try_merge_extent_node()`, and `__update_extent_tree_range()`.
- Data structures: per-inode `extent_tree` objects stored in per-type radix trees, with rb-tree indexed `extent_node`s, a cached node pointer, a “largest read extent” fast path, and global LRU/zombie lists for shrinker-style reclamation. Slab caches `extent_tree_slab` and `extent_node_slab` back allocations.
- Configuration/policy: read cache requires `READ_EXTENT_CACHE` and regular files; age cache requires `AGE_EXTENT_CACHE` and regular files/directories. Compressed files, cold files, alias-device inodes, and `FI_NO_EXTENT` flags alter eligibility. Compression also adds `c_len` handling to prevent unsafe merges.
- Integration role: this is a performance layer used by mapping and I/O code, especially `data.c`. Lookup can bypass dnode traversal; update hooks run when block mappings change. Stats reported in `debug.c` are derived from the counters maintained here.
- Notable algorithms: lookup checks the cached node and the “largest” read extent before rb-tree traversal. Updates invalidate overlapping ranges, split/merge neighboring extents, optionally mark the inode `FI_NO_EXTENT` if the cache becomes too fragmented, and maintain LRU ordering. Age computation uses weighted averaging against `allocated_data_blocks`.
- Risks: correctness depends on non-overlapping extents and careful lock discipline across per-tree rwlocks, global extent locks, and zombie-tree lifecycle. Bugs here can silently corrupt cache results rather than metadata itself, causing wrong mapping fast paths or misclassified block age. Compression-aware merge constraints are easy to break accidentally.
- Study notes: read `__update_extent_tree_range()` closely; it is the mutation center for both cache types. Then compare `EX_READ` and `EX_BLOCK_AGE` behavior to see which fields and merge rules differ.
