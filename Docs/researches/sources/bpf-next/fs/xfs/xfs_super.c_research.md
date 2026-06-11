# Research: sources/bpf-next/fs/xfs/xfs_super.c

Source group: `group-003707-8ba63c9571e9`
Grouped report: `Docs/researches/groups/group-003707-8ba63c9571e9_research.md`

## `sources/bpf-next/fs/xfs/xfs_super.c`
- Purpose: primary XFS filesystem registration, mount/remount/unmount orchestration, mount-option parsing, device setup, workqueue/cache initialization, superblock ops, and module init/exit.
- Important symbols/configuration:
  - Mount parsing: `xfs_fs_parameters[]`, `xfs_fs_parse_param()`, `xfs_fs_validate_params()`, `xfs_finish_flags()`, `xfs_mount_set_dax_mode()`, `dax_param_enums`.
  - Mount lifecycle: `xfs_fs_fill_super()`, `xfs_fs_get_tree()`, `xfs_fs_reconfigure()`, `xfs_fs_put_super()`, `xfs_kill_sb()`.
  - Device/workqueue/counter setup: `xfs_open_devices()`, `xfs_setup_devices()`, `xfs_init_mount_workqueues()`, `xfs_init_percpu_counters()`, `xfs_inodegc_init_percpu()`.
  - Super ops: `xfs_super_operations` wires sync, freeze/unfreeze, statfs, show_options, shrinker hooks, shutdown, stats, and fs error reporting.
  - Module init/exit: `init_xfs_fs()` / `exit_xfs_fs()` initialize caches, workqueues, procfs, sysctl, sysfs, quota, and register the filesystem type.
- Dependencies: extensive reliance on XFS subsystems (`log`, `quota`, `reflink`, `inodegc`, blockgc, zoned RT, scrub stats, healthmon, sysfs/procfs/sysctl`) and VFS/kernel facilities (`fs_context`, `super_operations`, workqueues, kmem caches, percpu counters, block device APIs).
- Integration role: this is the top-level coordinator tying together global module state (`xfs_debugfs`, `xfs_kset`, global `xfsstats`), per-mount state (`struct xfs_mount`), and VFS-visible behaviors.
- Risks:
  - `suffix_kstrtoint()` and `suffix_kstrtoull()` assign `*res = _res << shift_left_factor` even when parsing fails, so callers may receive garbage on error paths.
  - Parsers assume non-empty strings before `last = strlen(value) - 1`; empty input would index before buffer start.
  - Mount/remount correctness depends on many staged cleanup labels; resource ordering is deliberate and fragile.
  - Feature gating is strict and scattered: DAX, reflink, zoned RT, V4 format, ASCII CI, quota combinations, and blocksize/page-cache limits all have separate policy checks.
- Study notes:
  - `xfs_fs_fill_super()` is the best entry point for mount flow study: parse/validate, open devices, init runtime structures, read superblocks, apply feature policy, mount fs, build root.
  - `xfs_remount_ro()` and `xfs_remount_rw()` show how background workers, reserve pools, and readonly transitions are coordinated.
  - `xfs_set_inode_alloc()` encodes inode32/inode64 allocation policy through per-AG flags rather than a single global toggle.
