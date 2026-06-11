# Research: sources/bpf-next/fs/btrfs/free-space-tree.c

Source group: `group-003537-18c3c171bb6d`
Grouped report: `Docs/researches/groups/group-003537-18c3c171bb6d_research.md`

## `sources/bpf-next/fs/btrfs/free-space-tree.c`
- Purpose: persistent free-space tree implementation (compat-ro feature) stored in B-trees rather than cache inodes. It creates, rebuilds, loads, updates, converts between extent and bitmap representations, and removes tree contents per block group.
- Important symbols: `btrfs_free_space_root`, `btrfs_set_free_space_tree_thresholds`, `btrfs_search_free_space_info`, `btrfs_convert_free_space_to_bitmaps`, `btrfs_convert_free_space_to_extents`, `modify_free_space_bitmap`, `add_free_space_extent`, `remove_free_space_extent`, `populate_free_space_tree`, `btrfs_create_free_space_tree`, `btrfs_delete_free_space_tree`, `btrfs_rebuild_free_space_tree`, `btrfs_load_free_space_tree`, `btrfs_delete_orphan_free_space_entries`.
- Dependencies/integration: built on tree operations (`btrfs_search_slot`, `btrfs_insert_empty_item`, `btrfs_del_items`, `btrfs_next_item`), block-group locking, transaction state, compat-ro feature bits, and caching control. It bridges extent-tree state into free-space records and serves as an alternate authoritative source for loading block-group free space.
- Risks/study notes: correctness hinges on extent-count accounting and representation conversion thresholds (`bitmap_high_thresh`/`bitmap_low_thresh`). The code carefully avoids deadlocks by using commit-root reads for loading and by special-casing block groups created while rebuilding. Orphan cleanup and `BLOCK_GROUP_FLAG_NEEDS_FREE_SPACE` / `BLOCK_GROUP_FLAG_FREE_SPACE_ADDED` are worth tracing because they protect rebuild/addition ordering.
