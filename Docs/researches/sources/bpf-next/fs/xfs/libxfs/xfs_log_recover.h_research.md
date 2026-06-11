# Research: sources/bpf-next/fs/xfs/libxfs/xfs_log_recover.h

Source group: `group-003690-003b4963e383`
Grouped report: `Docs/researches/groups/group-003690-003b4963e383_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_log_recover.h`
Purpose: defines recovery-time dispatch interfaces, recovery item containers, and small recovery helpers.

Important symbols/configuration:
- `struct xlog_recover_item_ops`: per-log-item recovery vtable with `reorder`, `ra_pass2`, `commit_pass1`, `commit_pass2`.
- `enum xlog_recover_reorder`: replay ordering buckets for recovered items.
- `struct xlog_recover_item`, `struct xlog_recover`: transient containers used while reconstructing transactions.
- Declarations for all per-item ops tables such as `xlog_inode_item_ops`, `xlog_buf_item_ops`, deferred-intent variants, and realtime variants.
- `XLOG_RHASH_*` and `XLOG_MAX_REGIONS_IN_ITEM`: transaction hash and region-count sizing.
- `xlog_recover_resv`: forces recovery intent transactions to `tr_logcount = 1`.

Dependencies:
- Tied to log manager, recovery passes, AIL intent management, and transaction reservation types.

Integration role:
- Recovery engine’s plug-in interface: each `XFS_LI_*` item type maps to one of these ops tables.
- `xlog_recover_resv` encodes a critical deadlock-avoidance policy for intent replay.

Risks:
- Replay ordering errors can violate buffer/inode/cancel dependencies.
- Recovery intent handling relies on exact refcount/AIL lifecycle described in comments.

Study notes:
- Read the comments on `commit_pass2`; they explain how recovered intents are rebuilt into live in-core intent items.
