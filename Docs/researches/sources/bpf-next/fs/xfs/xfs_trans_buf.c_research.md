# Research: sources/bpf-next/fs/xfs/xfs_trans_buf.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_trans_buf.c`
- Purpose: transaction-facing buffer attachment and state management for XFS metadata buffers.
- Important symbols: buffer lookup `xfs_trans_buf_item_match`, join helpers `_xfs_trans_bjoin` / `xfs_trans_bjoin`, acquisition APIs `xfs_trans_get_buf_map`, `xfs_trans_read_buf_map`, release/detach `xfs_trans_brelse`, `xfs_trans_bdetach`, state setters `xfs_trans_dirty_buf`, `xfs_trans_log_buf`, `xfs_trans_binval`, `xfs_trans_ordered_buf`, and buffer-type tagging helpers.
- Dependencies/config: depends on `struct xfs_buf`, `struct xfs_buf_log_item`, transaction item list `tp->t_items`, buffer cache/read APIs, log-item flags, and iodone handlers such as `xfs_buf_inode_iodone` / `xfs_buf_dquot_iodone`.
- Integration role: this is the transaction wrapper around raw buffers. It ensures a buffer has a log item, ties reference/lifetime to the transaction, tracks recursive acquisition, and records logging semantics needed by commit, AIL insertion, recovery, and iodone cleanup.
- Risks: recursion handling (`bli_recur`) and refcount assumptions are correctness-critical; releasing a non-dirty/non-stale buffer detaches it immediately, which differs from dirty/stale cases; stale/invalidation path rewrites multiple flags and zeroes logged region maps, so ordering bugs would impact replay safety.
- Study notes: compare `xfs_trans_dirty_buf`, `xfs_trans_log_buf`, `xfs_trans_binval`, and `xfs_trans_ordered_buf`; they all mark transaction dirtiness but mean different recovery/writeback behavior.
