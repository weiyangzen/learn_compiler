# Research: sources/bpf-next/fs/romfs/super.c

Source group: `group-003657-28d8fa5e6dc9`
Grouped report: `Docs/researches/groups/group-003657-28d8fa5e6dc9_research.md`

## `sources/bpf-next/fs/romfs/super.c`
- Purpose: core ROMFS superblock and inode implementation for block- or MTD-backed mounts. It wires mount context setup, superblock validation, inode instantiation, directory traversal, page-backed file reads, stats, and module registration.
- Important symbols/configuration: `romfs_modemap` maps on-disk type bits to Linux modes; `romfs_read_folio()` serves regular-file data through `romfs_dev_read()`; `romfs_readdir()` and `romfs_lookup()` walk ROMFS linked directory entries; `romfs_iget()` resolves hard-link chains and initializes inode ops/fops; `romfs_fill_super()` validates magic/checksum and creates the root dentry; `romfs_get_tree()` chooses `get_tree_mtd()` or `get_tree_bdev()` under `CONFIG_ROMFS_ON_MTD` / `CONFIG_ROMFS_ON_BLOCK`.
- Dependencies: heavily depends on helpers/macros from `internal.h` (`ROMFS_I`, `ROMFH_*`, `romfs_dev_read`, `romfs_maxsize`, string helpers) plus VFS primitives (`iget_locked`, `d_make_root`, `address_space_operations`).
- Integration role: this is the mount-time and inode-time bridge between ROMFS image format and generic VFS. Regular files use `romfs_ro_fops` from elsewhere; symlinks use pagecache-backed symlink ops; device nodes go through `init_special_inode()`.
- Risks: `romfs_readdir()` returns `0` even after read errors, so failure is mostly converted into early EOF; checksum validation is only done for the initial superblock, with a `XXX` note in `romfs_iget()` for per-inode checks; `sb->s_fs_info` is used as an integer-sized image-size slot via cast, which is compact but non-obvious.
- Study notes: root inode position is derived from superblock name length and ROMFS header padding rules; directory inode `i_size` is set to metadata size, not child span; hard links are represented as chained headers whose `spec` points at the real inode.
