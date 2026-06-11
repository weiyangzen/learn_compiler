# Research: sources/bpf-next/fs/afs/security.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/security.c`
- Purpose: key acquisition and permission caching/checking for AFS ACL-based access control.
- Important symbols/configuration: anonymous-key allocation `afs_alloc_anon_key()`, key fetchers `afs_request_key()` / `_rcu()`, permit-cache object `afs_permits`, cache insertion `afs_cache_permit()`, lookup `afs_check_permit()` / `_rcu()`, VFS hook `afs_permission()`.
- Dependencies: RxRPC keys, vnode validation/status fetch, hash table + RCU + spinlock synchronization, and vnode/volume callback break counters.
- Integration role: bridges keyrings to per-vnode access decisions and memoizes `CallerAccess` results until invalidated by callback or key change.
- Risks: cache correctness depends on callback coherency; `afs_cache_permit()` uses optimistic construction and shared hashed permit-list deduplication, so ordering/refcount rules matter; permission logic combines ACL bits with inode mode bits.
- Study notes: the cache is immutable/shareable once built; focus on invalidation rules and how anonymous access differs from keyed access.
