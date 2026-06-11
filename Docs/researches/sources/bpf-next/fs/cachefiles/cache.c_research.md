# Research: sources/bpf-next/fs/cachefiles/cache.c

Source group: `group-003551-b237bf66ab3b`
Grouped report: `Docs/researches/groups/group-003551-b237bf66ab3b_research.md`

## `sources/bpf-next/fs/cachefiles/cache.c`
- **Purpose:** High-level cache lifecycle management: register/unregister a cache, validate the backing filesystem, compute culling thresholds, check free space, and withdraw active objects/volumes.
- **Important symbols:** `cachefiles_add_cache()`, `cachefiles_has_space()`, `cachefiles_withdraw_cache()`, plus internal helpers `cachefiles_withdraw_objects()`, `cachefiles_withdraw_fscache_volumes()`, `cachefiles_withdraw_volumes()`, `cachefiles_sync_cache()`.
- **Dependencies:** Uses FS-Cache cache registration (`fscache_acquire_cache`, `fscache_add_cache`, withdraw/relinquish APIs), VFS path lookup/statfs/sync, security credential overrides, and directory helpers from `namei.c`.
- **Integration role:** Entry point after daemon `bind`; establishes `cache->mnt`, root directories (`cache`, `graveyard`), backing FS constraints, and runtime watermarks used by write/create paths.
- **Risks:** Backing filesystem capability checks are strict and central; mis-sized blocksize or unsupported inode ops abort registration. Withdrawal iterates shared lists under spinlocks and retry loops, so ordering and reference handling are critical.
- **Study notes:** Follow `cachefiles_add_cache()` together with `daemon.c:bind` and `volume.c` to understand startup; `cachefiles_has_space()` feeds culling and no-space counters used in write/create decisions.
