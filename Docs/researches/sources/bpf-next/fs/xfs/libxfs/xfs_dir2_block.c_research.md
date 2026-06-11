# Research: sources/bpf-next/fs/xfs/libxfs/xfs_dir2_block.c

Source group: `group-003687-c6ab11d21f54`
Grouped report: `Docs/researches/groups/group-003687-c6ab11d21f54_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_dir2_block.c`
- Purpose: implementation of single-block directory format operations: verification, initialization, lookup, add/remove/replace, and conversions between shortform, block, and leaf representations.
- Important symbols: `xfs_dir_startup`, `xfs_dir3_block_buf_ops`, `xfs_dir3_block_{read,init}`, `xfs_dir2_block_{addname,lookup,removename,replace}`, `xfs_dir2_block_need_space`, `xfs_dir2_block_compact`, `xfs_dir2_leaf_to_block`, `xfs_dir2_sf_to_block`.
- Dependencies: uses directory geometry from `xfs_dir2.h`, data-block helpers (`xfs_dir2_data_*`, `xfs_dir3_data_*`), DA buffer/grow/shrink helpers, and mount/inode transaction infrastructure. It shares name hashing via `xfs_da_hashname`.
- Integration role: this is the concrete backend for directories that fit in one dirblock. Higher-level code dispatches here when `xfs_dir2_format` returns `XFS_DIR2_FMT_BLOCK`.
- Risks: free-space accounting is intricate because data entries grow upward and leaf/tail metadata grow downward in the same block. Stale leaf reuse and compaction (`xfs_dir2_block_need_space`, `xfs_dir2_block_compact`) are easy places for off-by-one or logging bugs. Lookup does binary search on hash then linear scan through duplicates, so correctness depends on stable hash ordering and exact name comparison.
- Study notes: read `xfs_dir3_block_verify` first, then `xfs_dir2_block_lookup_int`, then `xfs_dir2_block_addname`. The conversion routines (`leaf_to_block`, `sf_to_block`) are valuable for understanding how the same logical directory content is repacked across formats.
