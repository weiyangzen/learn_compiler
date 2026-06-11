# Research: sources/bpf-next/fs/ext4/super.c

Source group: `group-003575-08b60fa3bad0`
Grouped report: `Docs/researches/groups/group-003575-08b60fa3bad0_research.md`

## `sources/bpf-next/fs/ext4/super.c`
- Purpose: central ext4 superblock and mount lifecycle implementation. It wires filesystem registration, fs_context parsing, mount/remount/unmount, journal setup, feature/geometry validation, error handling, lazy inode-table init, quota hooks, NFS export hooks, checksum helpers, and superblock persistence.
- Important symbols/configuration:
  - `ext4_context_ops`, `ext4_sops`, `ext4_export_ops`, `ext4_fs_type`, plus optional `ext2_fs_type` / `ext3_fs_type` aliases.
  - Mount parsing pipeline: `ext4_param_specs[]`, `ext4_mount_opts[]`, `ext4_parse_param()`, `ext4_validate_options()`, `ext4_check_opt_consistency()`, `ext4_apply_options()`.
  - Mount state carrier: `struct ext4_fs_context` with `spec` bits like `EXT4_SPEC_*` to distinguish explicitly supplied options.
  - Superblock IO/checksum helpers: `ext4_sb_bread*()`, `ext4_superblock_csum*()`, `ext4_group_desc_csum*()`.
  - Lifecycle core: `ext4_fill_super()`, `__ext4_fill_super()`, `ext4_put_super()`, `ext4_reconfigure()`, `ext4_kill_sb()`.
  - Journal path: `ext4_load_journal()`, `ext4_load_and_init_journal()`, `ext4_init_journal_params()`, `ext4_clear_journal_err()`, `ext4_mark_recovery_complete()`.
  - Error path: `save_error_info()`, `ext4_handle_error()`, `update_super_work()`, `__ext4_error*()`, `__ext4_std_error()`.
  - Background init: lazy inode-table state in `ext4_li_info`, `ext4_li_request`, `ext4_lazyinit_thread()`.
- Dependencies/integration:
  - Heavy coupling to `jbd2` journaling, block layer buffer heads, VFS `fs_context`, quota, fscrypt, fsverity, DAX, Unicode/casefold, sysfs/procfs, mballoc, extents, orphan handling, and ext4 metadata checksum code.
  - Calls into many ext4 subsystems declared elsewhere: inode IO, mballoc, xattr, orphan cleanup, fast commit, extent status tree, system zone management, MMP, etc.
  - `sysfs.c` depends on exported routines and state here, e.g. `ext4_seq_options_show()`, `print_daily_error_info()`, `ext4_register_sysfs()`, `ext4_notify_error_sysfs()`.
- Integration role:
  - This is the top-level orchestrator for an ext4 mount. It validates the on-disk format, derives runtime policy from superblock defaults plus mount options, initializes per-sb structures, then exposes the filesystem through `super_operations`.
  - It also acts as the bridge between persistent on-disk error state and runtime error policy, deciding whether to continue, remount read-only, abort the journal, or panic.
- Risks:
  - Extremely stateful code with many config gates (`CONFIG_QUOTA`, `CONFIG_UNICODE`, `CONFIG_FS_DAX`, `CONFIG_EXT4_DEBUG`, etc.); behavior changes materially across builds.
  - Mount/remount logic is subtle: option parsing uses mask/value/spec fields, and remount must preserve lock ordering (`s_writepages_rwsem`, journal locks, `s_umount`).
  - Error handling mixes immediate writes, deferred workqueue updates, journal aborts, and emergency read-only state; easy area for missed persistence or recursion bugs.
  - Geometry/descriptor checks are critical ABI/on-disk correctness boundaries; silent corruption prevention relies on these routines.
- Study notes:
  - Best reading path: `ext4_fill_super()` -> `__ext4_fill_super()` -> validation helpers -> journal init -> root inode load -> `ext4_setup_super()`.
  - For mount options, trace `ext4_param_specs[]` + `ext4_mount_opts[]` into `ext4_parse_param()` and then into `ext4_apply_options()`.
  - For persistence of counters/errors, focus on `ext4_update_super()` / `ext4_commit_super()`.
  - For background initialization behavior, isolate `ext4_register_li_request()` and `ext4_lazyinit_thread()`.
