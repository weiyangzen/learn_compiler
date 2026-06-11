# Research: sources/bpf-next/fs/xfs/libxfs/xfs_attr.c

Source group: `group-003684-e823968ddd58`
Grouped report: `Docs/researches/groups/group-003684-e823968ddd58_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_attr.c`
- Purpose: top-level XFS xattr orchestration. It chooses shortform vs single-leaf vs node/tree handling, owns the transaction-facing `get`/`set`/`remove`/`replace` flow, and drives the deferred attr state machine via `xfs_attr_set_iter`.
- Important symbols:
  - `xfs_inode_hasattr`, `xfs_attr_is_leaf`: format detection helpers used throughout the stack.
  - `xfs_attr_get[_ilocked]`, `xfs_attr_set`: public entry points for lookup and mutation.
  - `xfs_attr_calc_size`, `xfs_attr_set_resv`: transaction reservation / block estimation for local vs remote values.
  - `xfs_attr_set_iter`: central delayed-op state machine over `enum xfs_delattr_state`.
  - `xfs_attr_setname`, `xfs_attr_removename`, `xfs_attr_replacename`: shortcut-to-shortform fast paths with fallback to deferred intents.
  - `xfs_attr_save_rmt_blk` / `xfs_attr_restore_rmt_blk`: preserve old remote-value location during replace.
  - `xfs_attr_intent_cache`: slab cache for deferred attr work items.
- Dependencies:
  - Calls into shortform helpers in `xfs_attr_leaf.c`/`xfs_attr_sf.h`, leaf/tree helpers in `xfs_attr_leaf.c`, remote-value handling in `xfs_attr_remote.c`, and parent-pointer hashing/validation in `xfs_parent.*`.
  - Relies on XFS transaction, bmap, deferred-op, inode extent-loading, and da-btree infrastructure.
- Integration role: this is the policy/control layer above leaf/tree implementations. It translates VFS-style attr operations into XFS-specific staged updates, including crash-safe replace flows using `XFS_ATTR_INCOMPLETE`.
- Risks:
  - `xfs_attr_is_leaf` intentionally cannot distinguish “single leaf + remote blocks” from true node format, so callers must tolerate conversion retries.
  - Replace/remove correctness depends on tightly ordered state transitions and on the sequential layout of enum values noted in the header.
  - `xfs_attr_fillstate` is stubbed out under `#if 0`; comments say buffer-path save/refill optimization is currently disabled.
  - Remote-value updates span multiple transactions; correctness depends on incomplete-flag flips and explicit remote-block invalidation/removal.
- Study notes:
  - Read this first for control flow, then map each state to the leaf/remote helpers it invokes.
  - `xfs_attr_complete_op` is the key “phase transition” helper for two-step replace operations, especially parent-pointer replace.
