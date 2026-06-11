# Research: sources/bpf-next/fs/jfs/super.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/super.c`
Purpose: JFS filesystem registration, mount/reconfigure/unmount lifecycle, superblock ops, quota hooks, freeze/unfreeze, and module init/exit.

Important symbols/configuration: `jfs_handle_error()/jfs_error()` implement `errors=` policy (`continue`, `remount-ro`, `panic`), `jfs_parse_param()` and `jfs_param_spec[]` define mount/remount options (`integrity`, `iocharset`, `resize`, quota flags, `uid/gid/umask`, `discard`), `jfs_reconfigure()` handles remount transitions and online resize, `jfs_fill_super()` builds `jfs_sb_info` and mounts root, `jfs_super_operations`/`jfs_export_operations` expose VFS hooks, quota helpers bypass pagecache with direct block mapping.

Dependencies/integration: talks to mount-time JFS helpers (`jfs_mount`, `jfs_mount_rw`, `jfs_umount`, `jfs_umount_rw`), metapage subsystem, tx manager threads, direct-mapping inode for metadata I/O, xattr handlers, ACL/quota subsystems, and NLS charset loading.

Risks: mount/reconfigure behavior is flag-heavy and changes persistence/integrity mode at runtime. Visible issue: `jfs_fill_super()` initializes `ret = -EINVAL` and several failure paths preserve that default instead of returning the real `rc`, so some mount failures may be flattened to `-EINVAL`. Freeze/unfreeze correctness depends on successfully shutting down and reinitializing the log around `txQuiesce/txResume`.

Study notes: separate “parse options into `jfs_context`” from “copy into `jfs_sb_info` and transition mount state”. The direct inode is central to metadata pagecache operations.
