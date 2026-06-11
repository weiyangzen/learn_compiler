# Research: sources/bpf-next/fs/sysfs/dir.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysfs/dir.c`
- Purpose: sysfs directory creation, removal, rename, move, and mount-point helpers.
- Important symbols: `sysfs_create_dir_ns()` creates a kobject directory in kernfs with namespace tagging and ownership; `sysfs_remove_dir()` clears `kobj->sd` under `sysfs_symlink_target_lock` before `kernfs_remove()`; `sysfs_rename_dir_ns()` and `sysfs_move_dir_ns()` delegate to `kernfs_rename_ns`; `sysfs_create_mount_point()` creates always-empty directories.
- Dependencies: `kobject`, `kernfs`, ownership helpers, global `sysfs_root_kn`, and symlink synchronization lock.
- Integration role: maps kobject lifetime into kernfs directory lifetime; removal-side lock exists specifically to protect symlink users that do not own the target kobject.
- Risks: `kobj->sd` is intentionally exposed and racy without `sysfs_symlink_target_lock`; duplicate creation is warned via `sysfs_warn_dup()`.
- Study notes: removal ordering matters more than creation here; understand why `kobj->sd = NULL` happens before `kernfs_remove()`.
