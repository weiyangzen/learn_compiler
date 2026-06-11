# Research: sources/bpf-next/fs/tracefs/inode.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/tracefs/inode.c`
- Purpose: main tracefs filesystem implementation, mount parsing, inode allocation, permission behavior, creation helpers, and remount propagation.
- Important symbols: `tracefs_alloc_inode()/tracefs_destroy_inode()` maintain a global RCU list of `tracefs_inode`; `tracefs_permission()/tracefs_getattr()` lazily derive ownership from mount root or instance root; `tracefs_parse_param()` handles `uid=`, `gid=`, `mode=`; `tracefs_apply_options()` propagates remount ownership changes, including into eventfs via `eventfs_remount()`; `tracefs_create_file()/tracefs_create_dir()/tracefs_create_instance_dir()` are exported creation APIs.
- Dependencies: VFS/fs_context/super_operations, sysfs mount point creation (`kernel_kobj`, `"tracing"`), fsnotify, security lockdown, eventfs hooks, simple pin/release helpers.
- Integration role: tracefs is a singleton anon-super filesystem used by tracing infrastructure, with extra semantics for instance directories and eventfs-backed dynamic content.
- Risks: remount updates cross RCU plus SRCU/mutex domains; dentry ops distinguish eventfs dentries by `d_fsdata`. `tracefs_syscall_mkdir/rmdir` temporarily drop inode locks to call subsystem callbacks, so callback code must handle races.
- Study notes: separate plain tracefs nodes from eventfs nodes. `TRACEFS_EVENT_INODE`, `TRACEFS_INSTANCE_INODE`, and permission-set flags drive many branches.
