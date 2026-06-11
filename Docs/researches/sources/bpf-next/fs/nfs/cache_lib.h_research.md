# Research: sources/bpf-next/fs/nfs/cache_lib.h

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/cache_lib.h`
- Purpose: header for the cache helper layer, exposing the deferred-request wrapper and registration/upcall APIs.
- Important symbols: `struct nfs_cache_defer_req` embeds both `cache_req` and `cache_deferred_req` plus `completion` and `refcount`; exported prototypes cover upcall launch, defer allocation/free, wait, and per-sb/per-net registration.
- Dependencies: `completion`, SUNRPC cache interfaces, and `refcount_t`.
- Integration role: consumers implement cache-specific logic on top of this small generic defer/upcall contract.
- Risks: no policy lives here; callers must respect the refcount/completion contract or they will race/free incorrectly.
- Study notes: `NFS_DELEGATION_FLAG_TIME` is unrelated; this header is narrowly scoped to cache helpers.
