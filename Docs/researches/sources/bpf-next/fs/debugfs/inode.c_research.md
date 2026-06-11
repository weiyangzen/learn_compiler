# Research: sources/bpf-next/fs/debugfs/inode.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/debugfs/inode.c`
- Purpose: debugfs filesystem/mount implementation plus creation/removal/rename APIs for files, directories, symlinks, and automount points.
- Important symbols/configuration: mount-global state `debugfs_mount`, `debugfs_mount_count`, `debugfs_registered`, `debugfs_enabled`; mount options via `debugfs_fs_info` and `debugfs_param_specs` (`uid`, `gid`, `mode`, `source`); dentry ops `debugfs_dops`; inode cache `debugfs_inode_cachep`.
- Dependencies: fs_context API, simplefs helpers (`simple_fill_super`, `simple_start_creating`, `simple_recursive_removal`), fsnotify, sysfs mount point registration, security lockdown checks in `debugfs_setattr`, and file-layer proxies from `file.c`.
- Integration role: this is the filesystem registration point (`register_filesystem` in `debugfs_init`) and the creator/remover API used by other kernel subsystems. It binds created dentries to persistent inodes with proxy fops and removal-safe `d_fsdata`.
- Risks: removal is synchronous with active users through `__debugfs_file_removed()`, so buggy file handlers can stall remove paths; `debugfs_create_file_unsafe()` intentionally shifts lifetime responsibility to callers; remount logic copies full option state, so semantics depend on defaults rather than “only changed fields”.
- Study notes: follow creation flow `debugfs_start_creating()` → `__debugfs_create_file()`/dir/symlink helpers → `d_make_persistent()`; pair with `file.c` for removal safety; `debugfs_change_name()` is a thin VFS rename wrapper using name snapshots and fsnotify.
