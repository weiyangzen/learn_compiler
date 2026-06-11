# Research: sources/bpf-next/fs/netfs/fscache_cookie.c

Source group: `group-003607-cb97dff5f543`
Grouped report: `Docs/researches/groups/group-003607-cb97dff5f543_research.md`

## `sources/bpf-next/fs/netfs/fscache_cookie.c`
Purpose: core FS-Cache cookie lifecycle/state-machine implementation for per-object cache entries, including acquisition, lookup, invalidation, LRU discard, withdrawal, relinquish, refcounting, and `/proc` exposure. Important symbols: global cookie hash/LRU/workqueue state, `__fscache_acquire_cookie()`, `__fscache_use_cookie()`, `__fscache_unuse_cookie()`, `__fscache_invalidate()`, `__fscache_relinquish_cookie()`, `fscache_begin_cookie_access()/end_cookie_access()`, and the central `fscache_cookie_state_machine()`. Dependencies/integration: relies on `struct fscache_volume`, backend `cache->ops` hooks (`lookup_cookie`, `prepare_to_write`, `withdraw_cookie`, `invalidate_cookie`), tracing/stat helpers, and wait/wake memory-ordering primitives; high-risk areas are the flag-heavy concurrency protocol, collision handling in the hash/LRU interaction, and state/access-count invariants that must stay consistent across async worker execution.
