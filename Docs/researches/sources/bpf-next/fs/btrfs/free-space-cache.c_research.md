# Research: sources/bpf-next/fs/btrfs/free-space-cache.c

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/free-space-cache.c`
- Purpose: in-memory free-space cache v1 implementation for block groups plus on-disk serialization/deserialization to per-block-group cache inodes. It manages free extents vs bitmap-backed regions, cluster allocation, trimming/discard state, and zoned-mode exceptions.
- Important symbols: `btrfs_free_space_cachep`/`btrfs_free_space_bitmap_cachep`; `struct btrfs_trim_range`; cache I/O helpers `io_ctl_*`; tree helpers `link_free_space`, `unlink_free_space`, `tree_search_offset`, `find_free_space`; bitmap helpers `search_bitmap`, `bitmap_clear_bits`, `btrfs_bitmap_set_bits`; lifecycle entry points `load_free_space_cache`, `btrfs_write_out_cache`, `btrfs_add_free_space`, `btrfs_remove_free_space`, `btrfs_find_space_for_alloc`, `btrfs_find_space_cluster`, trim functions, and v1 toggles `btrfs_free_space_cache_v1_active` / `btrfs_set_free_space_cache_v1_active`.
- Dependencies/integration: tightly coupled to `btrfs_block_group`, `btrfs_fs_info`, transaction machinery, extent locking, discard control, inode items, and free-space cache inode lookup/creation/removal. It also coordinates with cluster lists, pinned extents in active transactions, and mount options like `DISCARD_SYNC`/`DISCARD_ASYNC`.
- Risks/study notes: heavy lock choreography (`ctl->tree_lock`, `block_group->lock`, `cache_writeout_mutex`, cluster locks, extent locks) and many state transitions (`disk_cache_state`, trim state, `BLOCK_GROUP_FLAG_IREF`) make races the main study target. Pay attention to extent-vs-bitmap conversion heuristics (`FORCE_EXTENT_THRESHOLD`, `extents_thresh`), CRC/generation validation of cache files, zoned-mode split paths, and trim-time temporary removal via `trimming_ranges` to avoid leaking free space across mount/crash cycles.
