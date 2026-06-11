# Research: sources/bpf-next/fs/f2fs/super.c

Source group: `group-003582-35c72a477bd7`
Grouped report: `Docs/researches/groups/group-003582-35c72a477bd7_research.md`

## `sources/bpf-next/fs/f2fs/super.c`
Purpose: central F2FS mount/superblock implementation. It parses mount options, validates feature/config compatibility, mounts and remounts the filesystem, manages checkpoint/GC/discard/quota threads, reads and writes raw superblocks/checkpoints, exposes `super_operations`, and owns module init/exit registration.

Important symbols/configuration:
- `struct f2fs_fs_context`, `f2fs_param_specs[]`, `f2fs_parse_param()`: fs_context-based option parsing with `opt_mask`/`spec_mask` tracking for remount-safe application.
- `f2fs_check_opt_consistency()`, `f2fs_apply_options()`, `default_options()`: three-phase option handling; many paths are gated by `CONFIG_QUOTA`, `CONFIG_UNICODE`, `CONFIG_F2FS_FAULT_INJECTION`, `CONFIG_F2FS_FS_COMPRESSION`, `CONFIG_BLK_DEV_ZONED`, `CONFIG_FS_ENCRYPTION`.
- `f2fs_fill_super()`, `__f2fs_remount()`, `kill_f2fs_super()`, `f2fs_put_super()`: mount, reconfigure, unmount lifecycle.
- `read_raw_super_block()`, `sanity_check_raw_super()`, `f2fs_sanity_check_ckpt()`, `f2fs_commit_super()`: on-disk validation and repair/rewrite of duplicated superblocks.
- `f2fs_sops`, `f2fs_fs_type`, `init_f2fs_fs()/exit_f2fs_fs()`: VFS integration and module-wide cache/subsystem registration.

Dependencies/integration role:
- Pulls in almost every core F2FS subsystem: node manager, segment manager, GC, xattrs, iostat, quota, fscrypt, fsverity, zoned block handling, sysfs/proc registration.
- `super.c` is the orchestration layer that wires feature helpers from the rest of `fs/f2fs/` into VFS mount/remount/shutdown flows.
- Exposes helpers consumed elsewhere, e.g. `max_file_blocks()` used by verity code.

Risks:
- Heavy state-machine complexity around remount rollback (`need_restart_*`, checkpoint toggling, RO/RW transitions).
- Many correctness paths depend on exact flag/lock ordering (`gc_lock`, `quota_sem`, `sb_lock`, `umount_mutex`, `SBI_*` flags).
- Feature/Kconfig combinations are subtle: zoned devices, casefold+unicode, quota feature vs journaled quota files, compression support, readonly images.
- Superblock “fixup” logic can mutate on-disk metadata during mount if alignment is off; recovery behavior differs for RO vs RW media.

Study notes:
- Trace mount flow: `f2fs_init_fs_context()` -> `f2fs_parse_param()` -> `f2fs_get_tree()` -> `f2fs_fill_super()`.
- For remount behavior, focus on `__f2fs_remount()` plus `f2fs_check_opt_consistency()` and rollback labels.
- For failure semantics, inspect `f2fs_handle_error()`, `f2fs_handle_critical_error()`, and checkpoint enable/disable paths.
