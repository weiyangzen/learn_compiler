# Research: sources/bpf-next/fs/smb/client/dfs_cache.c

Source group: `group-003660-88ce5f94dec8`
Grouped report: `Docs/researches/groups/group-003660-88ce5f94dec8_research.md`

## `sources/bpf-next/fs/smb/client/dfs_cache.c`
- Purpose: global DFS referral cache with lookup, refresh, target hint management, remount refresh, procfs inspection/flush, and background refresh work.
- Important symbols: `struct cache_entry` stores canonical path, TTL/expiry, referral metadata, target list, and preferred target hint; `dfs_cache_find()` is the main lookup-and-refresh API; `dfs_cache_noreq_find()` is read-only cache lookup; `cache_refresh_path()` is the core fetch/update path; `dfs_cache_refresh()` periodically refreshes DFS sessions and tcons.
- Configuration/data limits: fixed hash table size (`CACHE_HTABLE_SIZE`), max entries (`CACHE_MAX_ENTRIES`), and TTL floor/default (`CACHE_MIN_TTL`, `CACHE_DEFAULT_TTL`). `dfs_cache_ttl` is a global atomic reduced to the minimum active TTL.
- Dependencies: uses `ses->server->ops->get_dfs_refer` via IPC tcons, `dns_resolve_unc()` for share-address matching, path normalization through NLS conversion, workqueue `dfscache_wq`, and superblock/tcon helpers for remount and prefix updates.
- Integration role: this is the persistence and target-selection layer for DFS. `connect.c` uses it for reconnect target counts/hints, `dfs.c` uses it for referral walking and target iteration, and remount/refresh paths use it to decide whether to force reconnect.
- Risks: locking is centered on global `htable_rw_lock`; refresh deliberately drops the read lock before network I/O to avoid deadlock with reconnect paths, so correctness relies on rechecking after reacquiring the lock. Target-hint updates use `READ_ONCE`/`WRITE_ONCE` without stronger synchronization. Canonicalization correctness depends on charset conversion and case-folding behavior.
- Study notes: the cache key is a canonicalized DFS path, not raw UNC input. Also note the distinction between refreshing a referral entry and deciding whether a current mounted target still matches any refreshed targets; that latter decision is what triggers reconnect in `__refresh_tcon_referral()`.
