# Research: sources/bpf-next/fs/jfs/symlink.c

Source group: `group-003602-6993169d1528`
Grouped report: `Docs/researches/groups/group-003602-6993169d1528_research.md`

## `sources/bpf-next/fs/jfs/symlink.c`
Purpose: publishes inode-operation tables for fast inline symlinks and extent-backed symlinks.

Important symbols/configuration: `jfs_fast_symlink_inode_operations` uses `simple_get_link`; `jfs_symlink_inode_operations` uses `page_get_link`. Both share `jfs_setattr` and `jfs_listxattr`.

Dependencies/integration: selected by `namei.c:jfs_symlink()` depending on whether the symlink target fits inline (`IDATASIZE`) or is written through xtree-backed storage and pagecache.

Risks: minimal locally; correctness depends on creation code setting `i_link`, `i_mapping->a_ops`, and the right inode ops.

Study notes: this file is just the dispatch table; the real storage policy is in `namei.c`.
