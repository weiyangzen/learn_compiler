# Research: sources/bpf-next/fs/hfs/extent.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/extent.c`
- Purpose: HFS extent tree logic plus file block mapping, file growth, and truncate/freeing of allocation extents.
- Important symbols: `hfs_ext_keycmp()` and `hfs_ext_build_key()` define extent-tree keys; `hfs_ext_find_block()` translates logical extent offsets; `hfs_ext_write_extent()/read_extent()` maintain an inode-local cached overflow extent record; `hfs_get_block()`, `hfs_extend_file()`, and `hfs_file_truncate()` are the main data-path entry points.
- Dependencies/integration: coordinates with the extent B-tree via `hfs_find_init()`/`hfs_brec_*`, allocation bitmap helpers `hfs_vbm_search_free()`/`hfs_clear_vbm_bits()`, and inode fork state in `struct hfs_inode_info`. Used by page-cache and direct/block I/O paths.
- Risks/study notes: inode fork state spans inline extents plus cached overflow extents, guarded by `extents_lock`; dirty cached extents must be flushed before cache replacement. Several paths assume only three extents per record and use manual block-count arithmetic, so off-by-one or stale-cache bugs would directly affect disk block mapping.
