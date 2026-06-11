# Research: sources/bpf-next/fs/orangefs/namei.c

Source group: `group-003649-610d90bcd9af`
Grouped report: `Docs/researches/groups/group-003649-610d90bcd9af_research.md`

## `sources/bpf-next/fs/orangefs/namei.c`
- Purpose: directory inode operations for create/lookup/unlink/symlink/mkdir/rename.
- Important symbols: `orangefs_create()`, `orangefs_lookup()`, `orangefs_unlink()`, `orangefs_symlink()`, `orangefs_mkdir()`, `orangefs_rename()`, `orangefs_dir_inode_operations`.
- Dependencies: OrangeFS operation protocol (`CREATE`, `LOOKUP`, `REMOVE`, `SYMLINK`, `MKDIR`, `RENAME`), inode constructors (`orangefs_new_inode`, `orangefs_iget`), and parent timestamp updates through `__orangefs_setattr()`.
- Integration role: translates VFS namespace mutations into OrangeFS RPCs and then populates/attaches VFS inodes and dentries.
- Risks: `orangefs_mkdir()` returns `ERR_PTR(ret)` at the end, which looks suspicious because success path sets `ret` to 0 only indirectly and the function signature expects a dentry pointer; worth verifying against caller expectations. Parent `nlink` is intentionally not maintained for directories.
- Study notes: lookup always goes to the server even when create intent might exist, to preserve correctness around `O_EXCL` and existing entries.
