# Research: sources/bpf-next/fs/inode.c

Source group: `group-003594-6e330562260b`
Grouped report: `Docs/researches/groups/group-003594-6e330562260b_research.md`

## `sources/bpf-next/fs/inode.c`
- Purpose: core VFS inode cache, allocation, hashing, lookup/insert, LRU reclaim, eviction, timestamp handling, privilege stripping on modification, and utility helpers shared by all filesystems.
- Important symbols: `inode_init_always_gfp`, `alloc_inode`, `new_inode`, `destroy_inode`, `evict`, `iput`, `iget_locked` / `iget5_locked` / `inode_insert5`, `insert_inode_locked`, `prune_icache_sb`, `touch_atime`, `file_modified`, `inode_set_ctime_current`, `timestamp_truncate`, `get_next_ino`, `iunique`.
- Dependencies: global inode hash (`inode_hashtable` with `inode_hash_lock`), per-superblock inode lists/LRU, security hooks, fsnotify, ACL handling, writeback, timestamp tracepoints, debugfs/sysctl under config guards, and many VFS-private helpers from `internal.h`.
- Integration role: this is the generic inode engine every filesystem plugs into via `super_operations`; filesystem-specific alloc/free hooks are layered around these primitives.
- Risks: lock ordering is critical and documented at the top; freeing waits on `I_FREEING`/`I_NEW` state transitions and RCU callbacks; multigrain timestamp code has subtle atomic `ctime` update rules; reclaim paths can invalidate mapping pages while isolating LRU entries.
- Study notes: separate it into subsystems when reading: allocation/init, hash lookup/insert, eviction/reclaim, and timestamp/update logic. The top-of-file locking comment is essential context for almost every helper.
