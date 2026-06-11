# Research: sources/bpf-next/fs/btrfs/tests/extent-map-tests.c

Source group: `group-003545-19868a15e0b0`
Grouped report: `Docs/researches/groups/group-003545-19868a15e0b0_research.md`

## `sources/bpf-next/fs/btrfs/tests/extent-map-tests.c`
- Purpose: regression and behavior tests for extent-map insertion, lookup, overlap handling, dropping/splitting, bytes-index ordering, pinned extents, compressed extent adjustment, and reverse mapping from physical to logical.
- Important symbols: `free_extent_map_tree()` tears down an inode extent-map RB tree with debug leak checks. `test_case_1`..`test_case_8` cover specific historical races/regressions around `btrfs_add_extent_mapping()` and `btrfs_drop_extent_map_range()`. `add_compressed_extent()` simplifies compressed-map setup. `test_rmap_block()` builds a chunk map and validates `btrfs_rmap_block()` results using `rmap_test_vector`.
- Dependencies: uses inode extent trees, extent-map/chunk-map allocators, mapping-tree insertion/removal, extent-drop helpers, block-group RAID/chunk mapping, and dummy devices/fs-info.
- Integration role: this is the most concentrated executable documentation for tricky extent-map semantics under overlap and partial-cache population scenarios, especially for concurrency-motivated `-EEXIST` paths.
- Risks: many tests are tied to precise current overlap-adjustment behavior, including returned sub-extent ranges and offsets; if extent-map merging or compressed-adjustment logic evolves, failures may reflect changed policy rather than corruption.
- Study notes: the leading block comments explain the intended race each case simulates. Cases 5, 7, and 8 are strong signals of historically fragile behavior.
