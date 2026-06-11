# Research: sources/bpf-next/fs/nfs/nfs42xattr.c

Source group: `group-003612-6087c457c97d`
Grouped report: `Docs/researches/groups/group-003612-6087c457c97d_research.md`

## `sources/bpf-next/fs/nfs/nfs42xattr.c`
Purpose: per-inode client-side cache for NFSv4.2 user xattrs and `listxattr` results, with memory reclaim via shrinkers.

Important symbols/configuration:
- `struct nfs4_xattr_cache` owns hash buckets, LRU hooks, `listxattr` special entry, and inode association.
- `struct nfs4_xattr_entry` stores name/value, inline-or-external value layout, kref, LRU membership, and bucket backpointer.
- `nfs4_xattr_get_cache`, `nfs4_xattr_discard_cache`, `nfs4_xattr_cache_unlink` control cache lifecycle and invalidation.
- `nfs4_xattr_cache_{add,get,remove,set_list,list,zap}` are the public API.
- Three shrinkers: cache objects, small entries, large entries; large entries are identified by `NFS4_XATTR_ENTRY_EXTVAL`.

Dependencies:
- NFS inode private state (`NFS_I(inode)->xattr_cache`, `cache_validity`).
- Generic kernel infra: `kref`, `list_lru`, `shrinker`, `jhash`, `kvmalloc`, spinlocks.
- Public declarations are exposed through `nfs4_fs.h`.

Integration role: `nfs42proc.c` populates or invalidates this cache after successful RPCs; inode eviction or invalidation paths can zap it. It avoids repeated GETXATTR/LISTXATTR RPCs and amortizes common query-allocate-retrieve flows.

Risks:
- Concurrency is the core complexity: bucket locks, `inode->i_lock`, `listxattr_lock`, and LRU callbacks intentionally invert lock order in shrinkers and rely on `trylock`.
- The `ERR_PTR(-ESTALE)` sentinel on `listxattr` is a non-obvious “draining” marker; misuse would corrupt cache replacement.
- Entry refcount/LRU removal rules are strict; shrinker code drops two refs for isolated entries by design.

Study notes: the best reading path is `nfs4_xattr_cache_add` -> `nfs4_xattr_get_cache` -> `nfs4_xattr_hash_add`, then compare to the shrinker isolate/free path to understand lifetime guarantees.
