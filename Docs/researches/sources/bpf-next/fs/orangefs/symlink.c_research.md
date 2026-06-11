# Research: sources/bpf-next/fs/orangefs/symlink.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/symlink.c`
- Purpose: defines the OrangeFS symlink inode-operations table.
- Important symbols: `orangefs_symlink_inode_operations` with `simple_get_link`, `orangefs_setattr`, `orangefs_getattr`, `orangefs_listxattr`, `orangefs_permission`, `orangefs_update_time`.
- Dependencies/integration: plugs OrangeFS generic inode/xattr/permission paths into VFS symlink handling.
- Risks/study notes: minimal file, but it shows symlinks are handled through the common OrangeFS metadata/xattr machinery rather than a symlink-specific implementation.
