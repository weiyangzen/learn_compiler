# Research: sources/bpf-next/fs/btrfs/extent_map.c

Source group: `group-003535-9c4a2ae0abae`
Grouped report: `Docs/researches/groups/group-003535-9c4a2ae0abae_research.md`

## `sources/bpf-next/fs/btrfs/extent_map.c`
- Purpose: In-memory extent map cache implementation for file extents and holes, including RB-tree storage, lookup/insert/remove, range replacement/splitting, merge policy, and shrinker-driven reclamation.
- Important symbols/configuration: `extent_map_cache` is the slab for `struct extent_map`. `btrfs_extent_map_tree_init()` initializes per-inode trees. Merge behavior is controlled by `can_merge_extent_map()`, `mergeable_maps()`, `merge_ondisk_extents()`, and `try_merge_map()`, with explicit exclusions for pinned, compressed, logging, or modified-list extents.
- Tree mechanics: `tree_insert()` enforces non-overlap in the RB tree. `lookup_extent_mapping()` supports exact-intersection and nearby lookup. `btrfs_add_extent_mapping()` handles `-EEXIST` by returning an overlapping existing map or trimming the new map via `merge_extent_mapping()`.
- Mutation paths: `btrfs_drop_extent_map_range()` removes or splits mappings across a logical range, preserving enough logging/full-sync semantics when split allocation fails. `btrfs_replace_extent_map_range()` repeatedly drops then inserts until overlap is gone. `btrfs_split_extent_map()` rewrites a pinned ordered-extent mapping into pre/mid pieces.
- Lifecycle/accounting: `btrfs_unpin_extent_cache()` clears `EXTENT_FLAG_PINNED`, sets generation, and retries merge. `btrfs_clear_em_logging()` clears logging flag and may merge. The code updates `fs_info->evictable_extent_maps` only for fstree/non-test cases.
- Shrinker path: `btrfs_free_extent_maps()` schedules async reclaim work; `btrfs_extent_map_shrinker_worker()` walks roots and inodes, opportunistically taking inode/tree locks and removing reclaimable extent maps. It respects modified extents by forcing full fsync where necessary.
- Dependencies: Depends on `extent_map.h`, inode/root/fs_info types, file generation state, IO-tree locking, workqueues, xarray/radix root indexing, and compression helpers.
- Integration role: This is the cache layer consulted by read/write/fiemap code before hitting on-disk file extent items. It also preserves enough generation/logging metadata for fast fsync and ordered-extent transitions.
- Risks: Correctness depends on preserving overlap invariants, reference counts, and modified-list semantics under concurrent lookup and shrink. Merge rules intentionally avoid compressed/logging/pinned cases; widening them incorrectly would break physical/transactional interpretation. Shrinker logic can force full fsync on eviction-sensitive cases.
- Study notes: Start with `struct extent_map` semantics from the header, then read `btrfs_add_extent_mapping()`, `btrfs_drop_extent_map_range()`, and `try_merge_map()`. The shrinker is secondary but important for memory-pressure behavior.
