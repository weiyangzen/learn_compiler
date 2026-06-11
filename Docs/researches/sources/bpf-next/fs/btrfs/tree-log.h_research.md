# Research: sources/bpf-next/fs/btrfs/tree-log.h

Source group: `group-003547-5d26a30dcf85`
Grouped report: `Docs/researches/groups/group-003547-5d26a30dcf85_research.md`

## `sources/bpf-next/fs/btrfs/tree-log.h`

Purpose: public interface and lightweight policy helpers for Btrfs tree logging. It exposes the logging context type, log/full-commit decision helpers, and entry points used by other Btrfs code to log, sync, replay, and maintain namespace updates in the log.

Important symbols/configuration:
- `BTRFS_NO_LOG_SYNC`: special non-error return meaning nothing needed to be logged/synced.
- `BTRFS_LOG_FORCE_COMMIT`: sentinel negative return used when tree-log semantics are unsafe and callers must fall back to a full transaction commit.
- `struct btrfs_log_ctx`:
  - Result/state: `log_ret`, `log_transid`, `logged_before`.
  - Behavior flags: `log_new_dentries`, `logging_new_name`, `logging_new_delayed_dentries`, `logging_conflict_inodes`.
  - Worklists: `ordered_extents`, `conflict_inodes`.
  - Optimization: reusable `scratch_eb` for cloning source leaves while copying to the log.
- Inline helpers:
  - `btrfs_set_log_full_commit()` and `btrfs_need_log_full_commit()` coordinate per-transaction fallback state via `fs_info->last_trans_log_full_commit`.

Dependencies and integration role:
- Depends on generic kernel list/fs/fscrypt types plus Btrfs transaction state (`transaction.h`).
- Declares the operational API consumed by inode, dentry, rename/unlink, mount-recovery, and transaction-commit paths:
  - log sync / cleanup / recovery: `btrfs_sync_log()`, `btrfs_free_log()`, `btrfs_free_log_root_tree()`, `btrfs_recover_log_trees()`
  - per-dentry/inode log updates: `btrfs_log_dentry_safe()`, `btrfs_del_dir_entries_in_log()`, `btrfs_del_inode_ref_in_log()`, `btrfs_log_new_name()`
  - transaction coordination: `btrfs_end_log_trans()`, `btrfs_pin_log_trans()`
  - pre-operation markers for unsafe namespace cases: `btrfs_record_unlink_dir()`, `btrfs_record_snapshot_destroy()`, `btrfs_record_new_subvolume()`

Risks / study notes:
- The header’s most important semantic contract is that callers must distinguish ordinary errors from `BTRFS_LOG_FORCE_COMMIT` and `BTRFS_NO_LOG_SYNC`.
- `btrfs_log_ctx` is not just bookkeeping; fields like `logging_new_name`, `ordered_extents`, and `scratch_eb` materially change behavior/performance in `tree-log.c`.
- The inline full-commit helpers are a global escape hatch for the current transaction; once set, later logging paths should expect to abort incremental logging and commit the whole transaction instead.
