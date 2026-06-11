# Research: sources/bpf-next/fs/hostfs/hostfs_kern.c

Source group: `group-003593-08727bca860e`
Grouped report: `Docs/researches/groups/group-003593-08727bca860e_research.md`

## `sources/bpf-next/fs/hostfs/hostfs_kern.c`
- Purpose: main UML hostfs VFS implementation mapping Linux inode/file/superblock operations onto host filesystem calls.
- Important symbols: `struct hostfs_fs_info`, `struct hostfs_inode_info`, inode cache setup, path builders (`dentry_name`, `inode_name`), file ops (`hostfs_open`, `hostfs_readdir`, `hostfs_fsync`), aops (`hostfs_read_folio`, `hostfs_writepages`, `hostfs_write_begin/end`), inode ops (`hostfs_create`, `hostfs_lookup`, `hostfs_rename2`, `hostfs_setattr`), and fs-context parsing/mount setup.
- Dependencies: host-side helpers declared in `hostfs.h`, VFS helpers (`iget5_locked`, `generic_permission`, `get_tree_nodev`, `super_setup_bdi`), page cache/folio APIs, and UML boot-option parsing via `__uml_setup`.
- Integration role: presents a full filesystem type named `"hostfs"` for UML, with path confinement rooted at `root_ino` and optional append-only host opening mode.
- Risks/study notes: path synthesis prepends `host_root_path` onto raw dentry paths, so mount confinement depends on that string composition being correct. Open-state reuse (`fd` plus `mode`) is synchronized with `open_mutex` but still sensitive to host-side rename/unlink behavior outside the guest. `hostfs_show_options()` computes output relative to `root_ino`, so boot-time and mount-time roots interact.
