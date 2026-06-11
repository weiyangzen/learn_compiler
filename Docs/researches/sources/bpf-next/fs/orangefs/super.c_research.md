# Research: sources/bpf-next/fs/orangefs/super.c

Source group: `group-003650-18eef63cfba2`
Grouped report: `Docs/researches/groups/group-003650-18eef63cfba2_research.md`

## `sources/bpf-next/fs/orangefs/super.c`
- Purpose: OrangeFS superblock, mount, remount, export-fh, inode-cache, and fs-context implementation.
- Important symbols: `orangefs_fs_param_spec`, `orangefs_parse_param()`, `orangefs_remount()`, `orangefs_get_tree()`, `orangefs_fill_sb()`, `orangefs_kill_sb()`, `orangefs_encode_fh()`, `orangefs_fh_to_dentry()`, inode cache ctor/init/finalize.
- Dependencies/integration: ties VFS mount flow to OrangeFS userspace via `ORANGEFS_VFS_OP_FS_MOUNT`, `FS_UMOUNT`, `FEATURES`, `STATFS`; depends on `orangefs_iget()`, xattr handlers, dentry ops, request mutex/list globals.
- Risks/study notes: mount success is coupled to userspace service availability; `orangefs_get_tree()` mutates userspace mount state before `sget_fc()` completes and compensates with explicit unmounts on failure; export handles serialize a 16-byte khandle plus `fs_id`; feature-query failure after a successful mount path is a good place to inspect for cleanup behavior.
