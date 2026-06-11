# Research: sources/bpf-next/fs/nfsd/filecache.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/filecache.c`
- Purpose: implements the NFSD open-file cache, including lookup/acquire APIs, GC-vs-non-GC lifetimes, inode-triggered invalidation, and cache/shrinker statistics.
- Important symbols: `struct nfsd_file` objects are allocated by `nfsd_file_alloc()` and acquired via `nfsd_file_do_acquire()` behind wrappers like `nfsd_file_acquire_gc()`, `nfsd_file_acquire()`, `nfsd_file_acquire_local()`, and `nfsd_file_acquire_dir()`. `nfsd_file_gc()`, `nfsd_file_lru_cb()`, and `nfsd_file_lru_scan()` drive eviction.
- Dependencies/configuration: uses `rhltable` keyed by inode pointer, `list_lru`, shrinker API, fsnotify marks, lease notifier callbacks, RCU, per-cpu stats, and optional `CONFIG_NFS_LOCALIO` invalidation during purge. It also depends on `fh_verify`, `nfsd_open_verified`, and `nfsd_open_break_lease` from the VFS-facing layer.
- Integration role: central performance path for READ/WRITE/COMMIT and local I/O. It reuses open state across RPCs, handles stale/open races, and coordinates with export flush/shutdown through `nfsd_file_cache_purge()`.
- Risks: concurrency is complex. `NFSD_FILE_PENDING`, `NFSD_FILE_HASHED`, LRU references, and refcounts must stay consistent or waiters can observe partially constructed entries. Invalidation is best-effort for GC entries only; non-GC callers own exact lifetime themselves. `nf_inode` is explicitly non-owning, so dereference bugs would be fatal.
- Study notes: the acquire path is worth reading end-to-end: verify FH, RCU lookup, optimistic allocate/insert, open, optional fsnotify mark attach, optional LRU add, then wake pending waiters. Also note separate delayed disposal queues per net namespace via `struct nfsd_fcache_disposal`.
