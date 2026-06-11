# Research: sources/bpf-next/fs/xfs/scrub/attr_repair.c

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/attr_repair.c`

Purpose: Salvages recoverable xattrs from a damaged attr fork into a temporary file, tracks live parent-pointer updates, then atomically swaps rebuilt attr contents back.

Important symbols/configuration:
- `struct xrep_xattr` is the central state: tempfile exchange state, staged key/value stores (`xfarray` + `xfblob`), parent-pointer replay state, live dir hook, scratch args.
- `xrep_setup_xattr` enables dirent fs gates when parent pointers are present and creates a tempfile.
- Salvage path: `xrep_xattr_recover_sf`, `xrep_xattr_recover_leaf`, `xrep_xattr_recover`, `xrep_xattr_salvage_attributes`.
- Staged replay path: `xrep_xattr_flush_stashed`, `xrep_xattr_insert_rec`.
- Parent-pointer concurrency path: `xrep_xattr_live_dirent_update`, `xrep_xattr_replay_pptr_updates`, `xrep_xattr_full_reset`.
- Commit path: `xrep_xattr_rebuild_tree`, `xrep_xattr_swap`, `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`.

Dependencies/integration:
- Uses tempfile/exchange helpers (`xrep_tempfile_*`, `xrep_tempexch_*`) and requires `xfs_has_exchange_range`.
- Uses xattr and parent-pointer operations (`xfs_attr_set`, `xfs_parent_set`, `xfs_parent_unset`), plus dir update hooks.
- Depends on scrub scratch buffer from `attr.h`, blob/array staging helpers, and reap helpers to remove old attr blocks.

Risks:
- Live parent-pointer updates during long repairs can invalidate previously flushed tempfile state; code handles this via full reset and by disabling mid-repair flushing afterward.
- Buffer-cache salvage of remote xattr blocks is tricky; comments explicitly warn about aliased multiblock buffers and crosslinked attr forks.
- Repair drops and reacquires transactions/locks multiple times; the correctness model depends on holding IOLOCK to block xattr mutation while allowing necessary temp-file operations.

Study notes:
- This is one of the more complex repair implementations because it repairs content, not just indexes.
- Read in three phases: salvage damaged attrs, keep tempfile in sync with live parent-pointer churn, then exchange attr forks atomically.
