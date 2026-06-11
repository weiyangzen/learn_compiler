# Research: sources/bpf-next/fs/jfs/xattr.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/xattr.c`
Purpose: JFS extended attribute implementation, including inline-vs-extent storage, namespace translation, list/get/set, transaction logging, and security xattr initialization.

Important symbols/configuration: `ea_buffer` tracks current/new EA storage; flags `EA_INLINE/EA_EXTENT/EA_NEW/EA_MALLOC`; `is_known_namespace()/copy_name()` map unknown on-disk prefixes into visible `"os2."` names; `ea_write*`, `ea_read*`, `ea_get()`, `ea_put()` implement storage transitions; public entry points are `__jfs_setxattr()`, `__jfs_getxattr()`, `jfs_listxattr()`, and per-namespace handlers in `jfs_xattr_handlers[]`. `jfs_init_security()` feeds LSM-provided xattrs into the same machinery.

Dependencies/integration: uses quota and block allocation for extent-backed EAs, metapages for direct EA I/O, transaction hooks via `txEA()`/`txCommit()`, inode `xattr_sem` plus `commit_mutex`, and JFS inode inline EA area.

Risks: malformed on-disk EA lists are partly validated by total-size checks and per-entry bounds during get/list, but the code is sensitive to corrupt lengths. Large EA updates can switch between inline, metapage, and kmalloc-backed buffers, so cleanup paths matter. Namespace remapping means unknown raw names are surfaced as `"os2."`, which is compatibility logic rather than a neutral pass-through.

Study notes: the core flow is `ea_get()` to materialize/edit a contiguous list, mutate it in memory, then `ea_put()` to choose inline or extent-backed storage and journal the descriptor update.
