# Research: sources/bpf-next/fs/ufs/namei.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/ufs/namei.c`
Purpose: VFS name/inode operations for UFS directories: lookup, create, link, unlink, mkdir/rmdir, symlink, mknod, rename.

Important symbols/configuration:
- `ufs_add_nondir()` centralizes non-directory create/link finalization and rollback.
- `ufs_lookup()` resolves names via `ufs_inode_by_name()` and `ufs_iget()`, then returns `d_splice_alias()`.
- `ufs_create()`, `ufs_mknod()`, `ufs_symlink()` allocate new inodes with `ufs_new_inode()`, assign inode/file/aops tables, dirty the inode, then link it into the directory.
- `ufs_mkdir()` increments parent link count up front, creates `"."`/`".."` via `ufs_make_empty()`, and returns `NULL` on success because mkdir inode ops return `struct dentry *`.
- `ufs_rename()` only accepts `RENAME_NOREPLACE`; directory renames update `..` via `ufs_dotdot()` / `ufs_set_link()`.

Dependencies:
- Internal UFS helpers from `ufs.h` and `util.h`: directory entry search/update, inode allocation, address-space ops, special-device encoding.
- VFS helpers: `d_instantiate*`, `inode_*link_count`, `page_symlink()`, `simple_symlink_inode_operations`.

Integration role:
- Binds UFS to Linux VFS through `ufs_dir_inode_operations`.
- Relies on lower-level directory-format and inode-write code elsewhere; this file is the policy/transaction layer for namespace changes.

Risks:
- `ufs_symlink()` branches between fast/slow symlink based on `s_maxsymlinklen`; incorrect superblock metadata would affect on-disk layout choice.
- `ufs_rename()` has multiple link-count and directory-entry update paths; failures after partial progress are sensitive.
- `idmap` and `excl` parameters are unused in visible code, so ownership/mapped-ids behavior must be handled elsewhere.

Study notes:
- Read together with `dir.c`, `inode.c`, and `ialloc.c` to follow full create/remove flows.
- The file closely mirrors classic Unix fs patterns: link-count bookkeeping before/after directory entry mutation is the main thing to track.
