# Research: sources/bpf-next/fs/ext2/namei.c

Source group: `group-003566-8bd786216679`
Grouped report: `Docs/researches/groups/group-003566-8bd786216679_research.md`

## `sources/bpf-next/fs/ext2/namei.c`
- Namespace/VFS glue for ext2: lookup, create, tmpfile, mknod, symlink, link, mkdir, unlink, rmdir, rename, and parent lookup.
- Important symbols: `ext2_lookup()`, `ext2_get_parent()`, `ext2_create()`, `ext2_tmpfile()`, `ext2_mkdir()`, `ext2_unlink()`, `ext2_rename()`, `ext2_dir_inode_operations`, `ext2_special_inode_operations`.
- Dependencies/integration: delegates directory layout work to `dir.c`, inode allocation to `ialloc.c`, inode setup to `inode.c`, and ACL/xattr/fileattr hooks into exported inode ops.
- Risks/study notes: rename is the most delicate path because it coordinates old/new entries, optional target replacement, and `..` rewiring for moved directories; many failure paths rely on correct link-count rollback, so this file is worth reading alongside `dir.c` and `ialloc.c`.
