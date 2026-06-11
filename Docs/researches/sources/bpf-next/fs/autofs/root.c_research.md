# Research: sources/bpf-next/fs/autofs/root.c

Source group: `group-003527-f9383563b8be`
Grouped report: `Docs/researches/groups/group-003527-f9383563b8be_research.md`

## `sources/bpf-next/fs/autofs/root.c`
- Purpose: autofs directory, dentry, automount-trigger, and ioctl control-plane behavior.
- Key symbols: `autofs_root_operations`, `autofs_dir_operations`, `autofs_dir_inode_operations`, `autofs_dentry_operations`, `autofs_d_automount()`, `autofs_d_manage()`, `autofs_lookup()`, `autofs_root_ioctl_unlocked()`, `AUTOFS_IOC_*` handling.
- Dependencies/integration: coordinates with wait/expire code (`autofs_wait`, `autofs_expire_*`), daemon mode checks (`autofs_oz_mode()`), active/expiring dentry lists in `sbi`, and VFS managed dentry flags for automount traps.
- Risks/study notes: concurrency is the main complexity: `lookup_lock`, `fs_lock`, unhashed dentry replacement, and rootless multi-mount cases; unlink/rmdir intentionally avoid normal negative-dentry semantics and instead route through expiring lists, which is easy to misread during debugging.
