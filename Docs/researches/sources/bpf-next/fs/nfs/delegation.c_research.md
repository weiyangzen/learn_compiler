# Research: sources/bpf-next/fs/nfs/delegation.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/delegation.c`
- Purpose: manages NFSv4 delegations over their full lifecycle: install, validate, reference, recall/return, revoke, reclaim after recovery, expiration testing, LRU pressure handling, and inode lookup by delegated filehandle.
- Important symbols: `nfs_inode_set_delegation()`, `nfs4_get_valid_delegation()`, `nfs4_have_delegation()`, `nfs4_inode_return_delegation()`, `nfs_async_inode_return_delegation()`, `nfs_expire_*()` helpers, `nfs_delegation_mark_reclaim()`, `nfs_reap_expired_delegations()`, and `nfs_delegation_find_inode()`.
- Dependencies: NFSv4 stateids, opens/locks, state manager scheduling, inode/superblock lifetime helpers, RCU, per-server delegation lists/hash tables, and credential management.
- Integration role: this is the client-side authority for delegated caching rights and their interaction with recalls, lease loss, and writeback/close behavior.
- Risks: concurrency is intricate, mixing RCU, `cl_lock`, `delegations_lock`, and per-delegation spinlocks; module parameter `delegation_watermark` influences hash sizing and LRU reclamation, and extreme values could stress assumptions in `nfs4_delegation_hash_alloc()`; several return/reclaim paths deliberately defer work to the state manager to avoid deadlocks.
- Study notes: active delegations live in both a per-server RCU list and a hash table keyed by filehandle; “referenced”, “returning”, “revoked”, “need reclaim”, and “test expired” are bitflags driving most transitions rather than separate objects.
