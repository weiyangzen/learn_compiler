# Research: sources/bpf-next/fs/xfs/libxfs/xfs_btree_mem.c

Source group: `group-003686-5f9f59ac0b4c`
Grouped report: `Docs/researches/groups/group-003686-5f9f59ac0b4c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_btree_mem.c`
- Purpose: backend for ephemeral in-memory btrees backed by an `xfs_buftarg`/xmbuf target instead of normal disk allocation.
- Important symbols:
  - Root/cursor hooks: `xfbtree_set_root`, `xfbtree_init_ptr_from_cur`, `xfbtree_dup_cursor`.
  - Lifecycle: `xfbtree_init`, `xfbtree_destroy`, `xfbtree_init_leaf_block`.
  - Block management: `xfbtree_alloc_block`, `xfbtree_free_block`, `xfbtree_get_minrecs`, `xfbtree_get_maxrecs`.
  - Transaction detachment: `xfbtree_trans_commit`, `xfbtree_trans_cancel`, `xfbtree_buf_match`.
- Dependencies/configuration:
  - Requires CRC-enabled filesystems and long pointers only; `xfbtree_init` rejects non-CRC or short-pointer configurations.
  - Depends on xmbuf helpers such as `xmbuf_finalize`, `xmbuf_trans_bdetach`, `xmbuf_verify_daddr`, and generic btree init/log plumbing.
- Integration role:
  - Supplies the `xfs_btree_ops` methods needed for `XFS_BTREE_TYPE_MEM`.
  - Lets online-repair-like workflows build trees in memory and flush them outside normal transaction commit rules.
- Risks:
  - `highest_bno` is monotonic except for freeing the last block; fragmentation/reuse is intentionally minimal.
  - `xfbtree_trans_commit` detaches buffers even on failure, so callers must treat failure as end-of-life for that staged state.
  - Geometry uses `XMBUF_BLOCKSIZE - XFS_BTREE_LBLOCK_CRC_LEN`; any format mismatch would skew min/max records.
- Study notes:
  - This file is small because most behavior is inherited from the generic engine; focus on how it satisfies allocation/root/minmax callbacks and how it short-circuits normal transaction semantics.
