# Research: sources/bpf-next/fs/xfs/libxfs/xfs_iext_tree.c

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_iext_tree.c`
Purpose: implements the in-core extent tree used by `xfs_ifork` for data/attr/COW extent maps. It packs each extent into `struct xfs_iext_rec` and stores them in a small fixed-size B+tree-like structure with linked leaves.

Important symbols/configuration:
- `struct xfs_iext_rec`, `xfs_iext_set`, `xfs_iext_get`: 128-bit packed encoding of `xfs_bmbt_irec` fields, including unwritten state bit.
- `NODE_SIZE`, `KEYS_PER_NODE`, `RECS_PER_LEAF`: compile-time fanout; tree shape is size-driven, not runtime-configurable.
- `struct xfs_iext_node`, `struct xfs_iext_leaf`: inner-node keys/pointers and leaf record arrays with `prev/next`.
- Cursor API: `xfs_iext_first/last/next/prev`, `xfs_iext_get_extent`, `xfs_iext_lookup_extent`, `xfs_iext_lookup_extent_before`.
- Mutation API: `xfs_iext_insert_raw/insert`, `xfs_iext_remove`, `xfs_iext_update_extent`, `xfs_iext_destroy`.
- `xfs_iext_inc_seq`: fork sequence counter used by higher layers to notice extent-tree changes.

Dependencies:
- Uses XFS extent bit-size constants from bmap format headers.
- Depends on `struct xfs_ifork`, `struct xfs_inode`, `struct xfs_iext_cursor`, and tracing/stats helpers.
- Allocation uses `kzalloc/krealloc/kfree` with `__GFP_NOFAIL`; tree correctness relies on `ASSERT`.

Integration role:
- Core in-memory extent index backing inode fork extent operations.
- Loaded from on-disk extents by `xfs_inode_fork.c`, later queried/updated by bmap, writeback, reflink, truncate, and flush paths.

Risks:
- Key update paths are subtle: first-key changes propagate upward via `xfs_iext_update_node`; bugs here corrupt lookup ordering.
- Rebalancing removes nodes only when mergeable or empty; underfull nodes can persist by design.
- `xfs_iext_destroy_node` is recursive; comment explicitly warns about stack use.
- Root handling differs between height 1 and taller trees; `if_bytes` and `if_height` must stay consistent.

Study notes:
- Treat this as a compact in-memory B+tree optimized for append-heavy extent workloads.
- Sequential append fast paths are explicit in both node and leaf split helpers.
- Lookup semantics return either containing extent or next extent after a hole, which is important for callers.
