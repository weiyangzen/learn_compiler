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

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap.h`
Public interface and shared definitions for block mapping. It exposes the per-allocation working set, bmapi flag vocabulary, special sentinel startblock values, fork/state helpers, and prototypes for mapping, unmapping, extent conversion, collapse/insert/split, deferred intents, and validation.

Important symbols/configuration:
- `struct xfs_bmalloca`: central mutable context for allocation/write paths. Carries transaction/inode, neighboring extents, requested offset/length, chosen block, cursor state, allocation mode flags, and behavioral booleans such as `eof`, `wasdel`, `aeof`, `conv`.
- `XFS_BMAPI_*` flags define the API contract: `ENTIRE`, `METADATA`, `ATTRFORK`, `PREALLOC`, `CONTIG`, `CONVERT`, `ZERO`, `REMAP`, `COWFORK`, `NODISCARD`, `NORMAP`, `EXTSZALIGN`.
- Sentinel mappings: `DELAYSTARTBLOCK` and `HOLESTARTBLOCK`.
- Merge/surgery state bits: `BMAP_LEFT_*`, `BMAP_RIGHT_*`, `BMAP_ATTRFORK`, `BMAP_COWFORK`.
- Deferred intent type and payload: `enum xfs_bmap_intent_type`, `struct xfs_bmap_intent`.

Dependencies and integration:
- This header ties together inode forks, transactions, btree cursors, iomap consumers, and deferred-op infrastructure.
- Inline helpers (`xfs_bmapi_whichfork`, `xfs_bmap_is_real_extent`, `xfs_bmap_fork_to_state`) normalize fork selection and extent classification for callers throughout XFS.

Risks and study notes:
- Flag combinations are semantically constrained; comments document forbidden mixes such as `PREALLOC|ZERO` and attr-fork restrictions for remap.
- `struct xfs_bmalloca` fields are tightly coupled to `xfs_bmap.c` control flow; misuse outside those paths would be easy.
- Good entry points for understanding the subsystem API surface are `xfs_bmapi_read`, `xfs_bmapi_write`, `xfs_bunmapi`, and `xfs_bmapi_convert_delalloc`.

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.c`
Implementation of the inode block-mapping btree (bmbt): record packing/unpacking, root conversion between on-disk inode format and in-memory block form, cursor operations, verifier/buffer ops, root resizing, staged-tree commit, owner change, and cache initialization.

Important symbols and behavior:
- Record codecs: `xfs_bmbt_disk_get_all`, `xfs_bmbt_disk_get_blockcount`, `xfs_bmbt_disk_get_startoff`, `xfs_bmbt_disk_set_all`. These encode/decode the packed two-word extent representation and unwritten flag bit.
- Root conversion: `xfs_bmdr_to_bmbt`, `xfs_bmbt_to_bmdr`.
- Cursor/btree ops wiring: `xfs_bmbt_init_cursor` plus the `xfs_bmbt_ops` table, which binds allocation/free hooks, key/record comparators, record synthesis, ordering checks, root reallocation, and verifier ops into generic `xfs_btree`.
- Allocation/free hooks: `xfs_bmbt_alloc_block`, `xfs_bmbt_free_block` allocate metadata blocks via AG allocator and update inode/quota accounting.
- Root resizing: `xfs_bmap_broot_realloc` and helper `xfs_bmbt_move_ptrs` manage the inode-resident root’s variable-size memory layout.
- Verifiers: `xfs_bmbt_verify`, `xfs_bmbt_read_verify`, `xfs_bmbt_write_verify`, `xfs_bmbt_buf_ops`.
- Lifecycle/cache: `xfs_bmbt_init_cur_cache`, `xfs_bmbt_destroy_cur_cache`.

Dependencies and integration:
- Built directly on generic btree framework and buffer verifiers.
- Consumed by `xfs_bmap.c` for all on-disk extent-tree operations and by staging/rebuild paths through `xfs_bmbt_commit_staged_btree`.
- Owner/rmap-aware allocation hooks tie bmbt metadata blocks into reverse-mapping and quota systems.

Risks and invariants:
- Packed record bitfields are correctness-critical; off-by-one or mask mistakes would corrupt file offsets, startblocks, or unwritten state.
- `xfs_bmbt_key_addr` uses `sizeof(struct xfs_bmbt_key *)` in pointer arithmetic, which is unusual-looking and worth scrutiny during review because nearby code uses record/object sizes, not pointer sizes.
- Root reallocation must preserve the split layout of keys and pointers inside inode memory; mis-sizing would corrupt the in-inode btree root.
- Verifiers only know generic structural bounds and not full fork-specific semantics; higher layers still validate extent semantics.

Study notes:
- Read `xfs_bmbt_ops` as the contract between mapping code and generic btree code.
- The on-disk/in-core root conversion helpers are essential to understanding why inode roots are handled differently from leaf/node blocks.

## `sources/bpf-next/fs/xfs/libxfs/xfs_bmap_btree.h`
Header for bmbt layout math, accessors, and external interfaces. It defines block/root sizing helpers, address calculation for records/keys/pointers in both in-core and on-disk root formats, and declarations for cursor/root/codec routines.

Important symbols/configuration:
- `XFS_BM_MAXLEVELS(mp, w)` exposes per-fork max btree depth computed at mount.
- Accessors: `xfs_bmbt_rec_addr`, `xfs_bmbt_key_addr`, `xfs_bmbt_ptr_addr`, `xfs_bmdr_rec_addr`, `xfs_bmdr_key_addr`, `xfs_bmdr_ptr_addr`, `xfs_bmap_broot_ptr_addr`.
- Size/layout helpers: `xfs_bmbt_block_len`, `xfs_bmap_broot_space_calc`, `xfs_bmap_broot_space`, `xfs_bmdr_space_calc`, `xfs_bmap_bmdr_space`.
- Interfaces for record codecs, cursor init, root conversion, root realloc, maxrecords/maxlevels, staged commit, and owner change.

Dependencies and integration:
- Encodes the layout contract shared by `xfs_bmap.c`, `xfs_bmap_btree.c`, and generic btree code.
- The inline address helpers are ABI-relevant in the sense that they define how packed bmbt structures are traversed in memory and on disk.

Risks and study notes:
- Layout helpers are low-level and easy to misuse; wrong `maxrecs`/size inputs will point into the wrong part of a root block.
- As in the `.c` file, `xfs_bmbt_key_addr` uses pointer-size arithmetic for key stepping, which deserves verification against the intended struct layout.
- This file is the quickest place to learn the physical structure of bmbt root vs. non-root blocks before diving into mutation code.
