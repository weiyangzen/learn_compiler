# Research: sources/bpf-next/fs/dcache.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/dcache.c`
- Purpose: core VFS dentry cache implementation: name storage/comparison, dentry allocation/freeing, alias management, lookup, rename/move, LRU/shrinker behavior, unmount pruning, and cache/sysctl initialization.
- Important symbols/configuration: `rename_lock` seqlock serializes rename-sensitive traversal; `dentry_hashtable`/`d_hash_shift` back the main lookup table; per-CPU counters `nr_dentry`, `nr_dentry_unused`, `nr_dentry_negative`; sysctls `vfs_cache_pressure`, `vfs_cache_pressure_denom`, `dentry-negative`; `external_name` handles long names with RCU-delayed freeing; `DCACHE_*` flags drive lifecycle and type state.
- Dependencies: deep coupling to VFS inode/superblock state, fsnotify, fscrypt, security hooks, RCU, seqcount/lockref, list_lru, sysctl/proc, runtime constants, slab caches, and mount code via `internal.h`/`mount.h`.
- Integration role: this is the shared dcache engine used by all filesystems. Filesystems plug in via `dentry_operations`, inode ops, aliasing (`d_splice_alias`, `d_obtain_alias`), and mount/unmount flows. Memory reclaim enters via `prune_dcache_sb()` and `shrink_dcache_*()`.
- Risks: extremely lock-order-sensitive (`i_lock`/`d_lock`/LRU/hash/root locks); many RCU + seqcount fast paths can fail subtly under rename races; negative dentry accounting depends on exact list-state flags; parallel lookup (`d_alloc_parallel`) and in-lookup hashing are easy to misuse; rename/move paths mutate parent/name/hash state under nested locking.
- Study notes: track lifecycle through `__d_alloc` → `d_add`/`d_instantiate` → `d_lookup`/`dput` → `__dentry_kill`; compare lockless lookup `__d_lookup_rcu()` with refcounted `__d_lookup()`; understand shrink flow `d_lru_*`, `select_collect*`, `shrink_dentry_list`; note how name snapshots/refcounted external names avoid rename/use-after-free races.
