# Research: sources/bpf-next/fs/xfs/xfs_trans.h

Source group: `group-003708-031f408052fd`
Grouped report: `Docs/researches/groups/group-003708-031f408052fd_research.md`

## `sources/bpf-next/fs/xfs/xfs_trans.h`
- **Purpose:** Kernel-internal XFS transaction API and type definitions. It declares the transaction object, log item abstraction, log item ops vtable, flags, and the buffer/inode/commit/cancel/reservation interfaces used across XFS.
- **Important symbols:** `struct xfs_log_item` models AIL membership, transaction membership, CIL vectors, and lifecycle flags; `struct xfs_item_ops` defines the per-item hooks (`iop_size`, `iop_format`, `iop_precommit`, `iop_committing`, `iop_push`, `iop_release`, etc.); `typedef struct xfs_trans` carries log/block/rt reservations, superblock deltas, attached log items, busy extents, deferred ops, and saved NOFS state.
- **Flags/configuration:** Log item flag bits `XFS_LI_IN_AIL`, `XFS_LI_ABORTED`, `XFS_LI_FAILED`, `XFS_LI_DIRTY`, `XFS_LI_WHITEOUT`, `XFS_LI_FLUSHING`; item-op flags `XFS_ITEM_RELEASE_WHEN_COMMITTED`, `XFS_ITEM_INTENT`, `XFS_ITEM_INTENT_DONE`; push return codes `XFS_ITEM_SUCCESS`, `XFS_ITEM_PINNED`, `XFS_ITEM_LOCKED`, `XFS_ITEM_FLUSHING`. `xfs_trans_set_sync(tp)` marks synchronous commit behavior.
- **Dependencies:** Requires XFS log, buffer, inode, quota, btree, and mount types, plus Linux list infrastructure and `memalloc_nofs_save/restore`. Many flag meanings and helper implementations live in other headers/C files.
- **Integration role:** This header is the contract between the generic transaction engine (`xfs_trans.c`) and every XFS subsystem that attaches buffers, inodes, deferred intents, and custom log items. It also exposes convenience wrappers for single-buffer get/read operations.
- **Study notes:** The split between `xfs_log_item` and `xfs_item_ops` is the key design seam: transaction code manages generic ordering/lifetime, while each concrete item type supplies formatting, pin/unpin, precommit, push, and release logic. The `t_dfops` list shows deferred work is part of transaction state, not a separate scheduler.
- **Risks:** `li_flags` must use atomic bitops as the comment states; racing updates without that rule would corrupt AIL/CIL state. `xfs_trans_set_context` / `xfs_trans_clear_context` save and restore NOFS allocation context, so mismatched lifecycle handling can leak process allocation state. The public structure layout is dense and invariant-heavy, which makes silent misuse easy if callers bypass helpers.
