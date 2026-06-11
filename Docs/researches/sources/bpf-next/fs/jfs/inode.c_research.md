# Research: sources/bpf-next/fs/jfs/inode.c

Source group: `group-003599-93802da2ac4f`
Grouped report: `Docs/researches/groups/group-003599-93802da2ac4f_research.md`

## `sources/bpf-next/fs/jfs/inode.c`
- Purpose: inode instantiation, writeback, eviction, block mapping, and truncate path. Major symbols are `jfs_iget()`, `jfs_commit_inode()`, `jfs_write_inode()`, `jfs_evict_inode()`, `jfs_get_block()`, `jfs_aops`, `jfs_truncate_nolock()`, and `jfs_truncate()`.
- Dependencies/integration/risk: this file is a central VFS bridge, wiring inode types to ops tables, calling extent/tree code (`xtLookup`, `extAlloc`, `xtTruncate`), transactions, quota, and pagecache helpers. Risks cluster around locking (`commit_mutex`, `IWRITE/IREAD_LOCK`), negative-size/corrupt symlink defense, and partial-write rollback via `jfs_write_failed()`.
