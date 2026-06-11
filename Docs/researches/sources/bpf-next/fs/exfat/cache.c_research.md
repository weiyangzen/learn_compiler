# Research: sources/bpf-next/fs/exfat/cache.c

Source group: `group-003565-90627227a086`
Grouped report: `Docs/researches/groups/group-003565-90627227a086_research.md`

## `sources/bpf-next/fs/exfat/cache.c`
- Purpose: per-inode cluster-chain cache for speeding FAT walks.
- Important symbols: `struct exfat_cache` stores a file-cluster to disk-cluster contiguous extent; `exfat_cache_lookup()` finds the best preceding/covering cached extent; `exfat_cache_add()` maintains an LRU of up to `EXFAT_MAX_CACHE` entries; `exfat_cache_inval_inode()` invalidates all cached extents by bumping `cache_valid_id`; `exfat_get_cluster()` is the main public lookup/walk routine.
- Dependencies: uses `exfat_ent_get()` from `fatent.c`, `exfat_inode_info` cache fields from `exfat_fs.h`, and spinlocks for inode-local cache concurrency.
- Integration role: `inode.c` block mapping uses this to reduce repeated FAT traversal for fragmented files.
- Risks/study notes: cache validity is versioned rather than globally synchronized; callers must tolerate cache misses/staleness. `exfat_get_cluster()` returns both the mapped cluster and contiguous run length, so downstream block mapping can batch sectors.
