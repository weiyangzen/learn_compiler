# Research: sources/bpf-next/fs/ntfs3/namei.c

Source group: `group-003636-560543c4ae5d`
Grouped report: `Docs/researches/groups/group-003636-560543c4ae5d_research.md`

## `sources/bpf-next/fs/ntfs3/namei.c`
- Purpose: directory/name operation layer for NTFS3, wiring VFS lookup/create/link/unlink/symlink/mkdir/rmdir/rename and case-insensitive dentry hashing/comparison to NTFS index/name machinery.
- Key symbol: `fill_name_de()` formats an NTFS directory entry (`NTFS_DE` + `ATTR_FILE_NAME`) from either preconverted Unicode or a VFS `qstr`; this is the common constructor used by create, link, unlink, and rename paths.
- VFS integration: `ntfs_lookup()` converts the pathname to UTF-16 and delegates to `dir_search_u()`; `ntfs_create()`, `ntfs_mknod()`, `ntfs_symlink()`, and `ntfs_mkdir()` funnel into `ntfs_create_inode()`; `ntfs_link()`, `ntfs_unlink()`, `ntfs_rmdir()`, and `ntfs_rename()` wrap locking, timestamp updates, and dirty marking around lower-level inode/index helpers.
- Parent/path handling: `ntfs3_get_parent()` resolves a parent from an `ATTR_NAME.home` reference for exportfs-like operations.
- Dentry semantics: `ntfs_d_hash()` and `ntfs_d_compare()` implement fast ASCII case-folding first, then fall back to UTF-16 conversion plus NTFS upcase-table comparison for non-ASCII names, matching Windows-style case-insensitive lookup.
- Dependencies: tightly coupled to `inode.c` and `index.c` through `ntfs_create_inode()`, `ntfs_link_inode()`, `ntfs_unlink_inode()`, `ni_rename()`, `dir_search_u()`, and UTF-16 conversion helpers.
- Risks: rename packs multiple temporary name entries into a single `PATH_MAX` allocation with layout assumptions enforced only by `static_assert`; lookup explicitly guards against null `i_op` from malformed non-base-record inodes, indicating real corruption exposure at this layer.
- Study notes: this is the clearest entry point for user-visible namespace operations; follow `fill_name_de()` into index insert/delete code to trace how Linux dentries become NTFS directory entries.
