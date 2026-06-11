## `sources/bpf-next/fs/btrfs/tree-log.c`

Purpose: implements Btrfs tree logging for `fsync`/`O_SYNC` style durability without forcing a full transaction commit. It covers both log writing and log replay: building per-subvolume log trees, syncing them to disk, replaying them at mount after crash, and falling back to full commits when rename/unlink/subvolume edge cases make log replay unsafe.

Important symbols and flow:
- Logging modes/stages:
  - `LOG_INODE_ALL` vs `LOG_INODE_EXISTS`: full inode logging vs minimal “inode must exist after replay”.
  - `LOG_WALK_PIN_ONLY`, `LOG_WALK_REPLAY_INODES`, `LOG_WALK_REPLAY_DIR_INDEX`, `LOG_WALK_REPLAY_ALL`: multi-pass replay pipeline.
- Replay state:
  - `struct walk_control` carries replay/freeing state, current leaf/key/slot, destination root, search path, and block-processing callback.
  - `btrfs_abort_log_replay()` / `do_abort_log_replay()` add rich diagnostics on replay failure, including current subvolume/log leaves.
- Log transaction lifecycle:
  - `start_log_trans()`, `join_running_log_trans()`, `btrfs_pin_log_trans()`, `btrfs_end_log_trans()`, `wait_log_commit()`, `wait_for_writer()`.
  - `btrfs_sync_log()` is the core commit path for the log tree plus the log-root tree and superblock update.
- Replay operations:
  - `overwrite_item()` replays inode/xattr/backref items into subvolume trees with inode-specific size/generation handling.
  - `replay_one_extent()` restores extent items, extent refs, qgroup accounting, checksum items, and inode byte accounting.
  - `replay_one_name()`, `replay_one_dir_item()`, `add_inode_ref()`, `unlink_old_inode_refs()`, `replay_dir_deletes()`, `replay_xattr_deletes()` rebuild namespace state and delete authoritative absences.
  - `fixup_inode_link_count()` / `fixup_inode_link_counts()` repair link counts after replay using a temporary fixup namespace keyed by `BTRFS_TREE_LOG_FIXUP_OBJECTID`.
- Logging operations:
  - `btrfs_log_inode()` is the main entry point for inode logging. It decides between full-copy and fast paths, logs xattrs, holes, changed extents, directory changes, delayed dir items, and conflicting inodes.
  - `copy_inode_items_to_log()`, `copy_items()`, `log_inode_item()`, `btrfs_log_changed_extents()`, `btrfs_log_prealloc_extents()`, `btrfs_log_holes()`, `btrfs_log_all_xattrs()`.
  - Directory-specific logging uses `log_directory_changes()`, `log_dir_items()`, `insert_dir_log_key()`, plus delayed item handling (`log_delayed_insertion_items()`, `log_delayed_deletion_items()`).
  - Rename/link/unlink incremental log maintenance is handled by `btrfs_del_dir_entries_in_log()`, `btrfs_del_inode_ref_in_log()`, `btrfs_log_new_name()`, and the pre-op markers `btrfs_record_unlink_dir()`, `btrfs_record_snapshot_destroy()`, `btrfs_record_new_subvolume()`.
- Recovery:
  - `btrfs_recover_log_trees()` runs pin pass, inode replay pass, dir-index pass, full replay pass, then commits to free pinned ranges safely.
  - `walk_log_tree()`, `walk_down_log_tree()`, `walk_up_log_tree()`, `process_one_buffer()`, `replay_one_buffer()`, `clean_log_buffer()` are the reusable tree walkers.

Dependencies and integration role:
- Tightly coupled to Btrfs core tree/extent/root infrastructure via helpers from `ctree.h`, `extent-tree.h`, `disk-io.h`, `backref.h`, `qgroup.h`, delayed inode machinery, checksum roots, root-tree operations, and fscrypt name handling.
- Integrates with transaction state (`btrfs_trans_handle`), per-root log state (`log_root`, `log_mutex`, `log_writers`, `log_ctxs`, `log_commit[]`), extent maps / ordered extents for fast fsync, and superblock update sequencing.
- Zoned filesystem handling is explicit in log tree creation and write ordering; `MIXED_GROUPS` and `NO_HOLES` change replay/logging behavior.

Key risks / tricky areas:
- Concurrency is the dominant complexity: many paths carefully avoid deadlocks by cloning leaves (`clone_leaf()`), using `memalloc_nofs_save()`, releasing search paths before mutating other trees, and serializing checksum logging.
- Correctness depends on replaying absence as well as presence. Directory range items (`BTRFS_DIR_LOG_INDEX_KEY`) and xattr deletion replay are essential; missing them would preserve stale names/xattrs after crash.
- Rename/unlink/subvolume cases are intentionally conservative. Several paths return `BTRFS_LOG_FORCE_COMMIT` when replay cannot safely represent namespace transitions.
- Link-count correctness is repaired after replay rather than maintained perfectly during replay; failure in fixup paths risks stale dentries or undeletable directories.
- Checksum overlap handling is subtle for reflinks/clones; both log-time and replay-time csum deletion/reinsertion avoid overlapping csum items.
- Fast fsync skips old extents aggressively; exceptions for reflinked extents, prealloc past EOF, holes, and evicted/logged inodes are easy places for regressions.

Study notes:
- Read this as two subsystems in one file: “log construction” and “crash replay”.
- The directory model is central: logged range items mean “the log is authoritative for this index interval”, so replay deletes anything in-range missing from the log.
- `logged_trans`, `last_unlink_trans`, `last_dir_index_offset`, `last_reflink_trans`, and runtime flags like `BTRFS_INODE_NEEDS_FULL_SYNC` / `BTRFS_INODE_COPY_EVERYTHING` drive most branching.
- The performance strategy is incremental logging plus selective fallbacks: preserve fast fsync where possible, but force full commits when namespace history becomes too ambiguous for replay.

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
