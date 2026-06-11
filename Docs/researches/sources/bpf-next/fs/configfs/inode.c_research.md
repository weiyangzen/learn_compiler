# Research: sources/bpf-next/fs/configfs/inode.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/configfs/inode.c`
Purpose: provides generic inode creation and setattr persistence for configfs. Important symbols: `configfs_setattr()`, `configfs_new_inode()`, `configfs_create()`, `configfs_get_name()`, `configfs_drop_dentry()`, and lockdep-specific inode lock-class assignment for nested default groups. Dependencies are VFS inode helpers, persistent per-dirent `iattr`, and optional `CONFIG_LOCKDEP` tracking via `s_depth`. Integration role: turns `configfs_dirent` state into live VFS inodes and preserves chmod/chown/timestamp mutations across inode recreation; study note is that configfs stores non-default attrs in `sd->s_iattr` rather than relying on inode persistence.
