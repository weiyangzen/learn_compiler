# Research: sources/bpf-next/fs/xfs/libxfs/xfs_bmap.c

Source group: `group-003685-29732c5ee44e`
Grouped report: `Docs/researches/groups/group-003685-29732c5ee44e_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap.c`
Core XFS block-mapping engine for inode forks. It manages extent lookup, allocation, conversion between in-inode extent arrays and bmap btrees, delayed allocation realization, unwritten/written state transitions, unmap/punch/remap, fork-format transitions, and deferred bmap intents. This is the main policy layer above generic btree/allocation code.

Important symbols and flows:
- Format/shape helpers: `xfs_bmap_compute_maxlevels`, `xfs_bmap_compute_attr_offset`, `xfs_default_attroffset`, `xfs_bmap_needs_btree`, `xfs_bmap_wants_extents`.
- Fork conversions: `xfs_bmap_btree_to_extents`, `xfs_bmap_extents_to_btree`, `xfs_bmap_local_to_extents[_empty]`, `xfs_bmap_add_attrfork*`, `xfs_bmap_add_attrfork`.
- In-core extent population: `xfs_iread_extents`, `xfs_iread_bmbt_block`; these bridge on-disk bmbt state into the inode’s in-memory extent cache.
- Lookup/query paths: `xfs_bmapi_read`, `xfs_bmap_first_unused`, `xfs_bmap_last_before`, `xfs_bmap_last_extent`, `xfs_bmap_last_offset`, `xfs_bmap_query_all`.
- Allocation/update paths: `xfs_bmapi_write`, `xfs_bmapi_allocate`, `xfs_bmap_add_extent_delay_real`, `xfs_bmap_add_extent_unwritten_real`, `xfs_bmap_add_extent_hole_real`.
- Free/remap/shape changes: `__xfs_bunmapi`, `xfs_bmap_del_extent_real`, `xfs_bmap_del_extent_delay`, `xfs_bmapi_remap`, `xfs_bmap_collapse_extents`, `xfs_bmap_insert_extents`, `xfs_bmap_split_extent`.
- Deferred work + validation: `xfs_bmap_map_extent`, `xfs_bmap_unmap_extent`, `xfs_bmap_finish_one`, `xfs_bmap_validate_extent[_raw]`, `xfs_bmap_complain_bad_rec`.

Dependencies and integration:
- Heavy coupling to generic XFS btree ops (`xfs_btree_*`), AG/block allocator (`xfs_alloc_*`), transaction/quota logging, reverse-mapping/refcount code, realtime allocator, iomap conversion, inode extent-cache helpers (`xfs_iext_*`), and health/sick-marking.
- Uses fork-specific state via `xfs_bmapi_whichfork` and `xfs_bmap_fork_to_state`; data, attr, and CoW forks share codepaths but differ in allowed states, quota/rmap handling, and on-disk persistence.

Risks and invariants:
- Extent surgery is extremely stateful: neighbor detection, contiguity checks, extent-count updates, delayed-indirect reservation accounting, quota/block counters, and rmap/refcount changes must stay synchronized.
- Many corruption guards depend on `XFS_IS_CORRUPT`, verifier callbacks, and debug-only assertions; logic bugs can become silent metadata divergence in non-debug builds if not caught by these checks.
- Btree/extents format transitions are sensitive because they change inode core shape, leaf block ownership, and logging requirements mid-operation.
- Delalloc conversion and unwritten conversion paths intentionally bend normal offset semantics to improve contiguity; callers must tolerate `-ENOSR` / retry-like behavior.

Study notes:
- Best read as layered state machines: first fork-format transitions, then `bmapi_read`, then `bmapi_write`, then `__xfs_bunmapi`.
- The three “add extent” helpers model the three mutation cases: hole->real, delalloc->real, unwritten<->written.
- Pay attention to when code updates only the in-core extent tree vs. both extent tree and bmbt cursor.
