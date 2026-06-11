# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree.c

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree.c`
- Purpose: generic XFS btree engine shared by AG-rooted, inode-rooted, and in-memory btrees. It owns block/header verification, cursor movement, lookup, insert/delete/rebalance, root promotion/demotion, block traversal, range queries, owner changes, and cache init/teardown.
- Important symbols:
  - Verification and CRC: `xfs_btree_magic`, `__xfs_btree_check_block`, `xfs_btree_check_block`, `xfs_btree_*block_*crc`, `xfs_btree_*_verify`.
  - Cursor/block access: `xfs_btree_get_block`, `xfs_btree_lookup_get_block`, `xfs_btree_increment`, `xfs_btree_decrement`, `xfs_btree_lookup`, `xfs_btree_get_rec`.
  - Mutation paths: `xfs_btree_update`, `xfs_btree_insert`, `xfs_btree_delete`, `xfs_btree_lshift`, `xfs_btree_rshift`, `xfs_btree_split`, `xfs_btree_new_root`, `xfs_btree_new_iroot`, `xfs_btree_kill_root`, `xfs_btree_kill_iroot`.
  - Geometry/addressing: `xfs_btree_rec_addr`, `xfs_btree_key_addr`, `xfs_btree_high_key_addr`, `xfs_btree_ptr_addr`, `xfs_btree_compute_maxlevels`, `xfs_btree_calc_size`, `xfs_btree_space_to_height`.
  - Traversal/query: `xfs_btree_visit_blocks`, `xfs_btree_query_range`, `xfs_btree_query_all`, `xfs_btree_has_records`, `xfs_btree_has_more_records`.
- Dependencies/configuration:
  - Heavily callback-driven through `cur->bc_ops`; correctness depends on per-btree implementations of compare, init, min/max records, root update, alloc/free, and ordering checks.
  - CRC/v5 behavior is gated by `xfs_has_crc(mp)`.
  - Special behaviors depend on `XFS_BTREE_TYPE_*`, `XFS_BTGEO_OVERLAPPING`, `XFS_BTREE_STAGING`, and `XFS_BTREE_BMBT_INVALID_OWNER`.
- Integration role:
  - This is the core abstraction layer all specific XFS btrees plug into.
  - Transaction/log integration is explicit via `xfs_trans_*`, `xfs_buf_*`, ordered buffer logging, sick-state marking, and tracepoints.
  - Includes support for inode-fork roots, AG roots, ephemeral memory trees, and staged bulk-loaded trees.
- Risks:
  - Indexing is 1-based inside blocks; many shifts/copies assume that.
  - Insert can invalidate the original cursor after multi-level splits.
  - Overlapping-interval trees require high-key maintenance; stale parent keys are a real failure mode.
  - Rebalancing/join/split paths are buffer- and sibling-pointer-heavy; off-by-one or wrong sibling updates would corrupt the tree.
  - Staging cursors intentionally reject normal alloc/free/dup paths.
  - `xfs_btree_visit_block` explicitly guards against cyclic sibling references; that is a notable corruption scenario.
- Study notes:
  - Read this in layers: header verification and addressing helpers first, then cursor navigation, then insert/delete balancing, then range-query logic.
  - The fastest way to understand a concrete btree is to pair this file with one `xfs_btree_ops` implementation and track how callbacks specialize the generic engine.
