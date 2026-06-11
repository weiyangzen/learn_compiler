# Research: sources/bpf-next/fs/nfsd/nfscache.c

Source group: `group-003620-ca2d04ea740c`
Grouped report: `Docs/researches/groups/group-003620-ca2d04ea740c_research.md`

## `sources/bpf-next/fs/nfsd/nfscache.c`
- Purpose: implements the duplicate reply cache (DRC) for `nfsd`, used to detect retransmitted RPC calls and either drop, replay, or newly process them.
- Important symbols: `struct nfsd_drc_bucket` is the per-bucket lock/RB-tree/LRU container; `nfsd_cache_lookup()` is the hot-path lookup/insert decision point; `nfsd_cache_update()` finalizes cache entries after reply encoding; `nfsd_reply_cache_scan()` is the shrinker reclaim path.
- Data structures: entries are keyed by RPC/NFS identity plus a weak checksum (`xid`, proc, addr, port, protocol, version, arg length, checksum); each bucket uses an RB-tree for lookup and an oldest-first LRU list for expiry/pruning.
- Capacity logic: `nfsd_cache_size_limit()` sizes the cache from low memory with a hard cap of `256k` entries; `nfsd_hashsize()` chooses a power-of-two bucket count from `TARGET_BUCKET_SIZE`.
- Dependencies: uses sunrpc transport/request state, Linux shrinker API, slab/vmalloc allocators, address helpers, checksumming, and `nfsd_net` stats/counters/tracepoints.
- Integration role: this is below protocol-specific XDR but above transport retries. `nfs4xdr.c` influences cache policy via `ntli_cachetype`; successful cached replies are appended directly into the reply `xdr_stream`.
- Security/correctness behavior: secure replies are not replayed to insecure requests (`RQ_SECURE` check); `nfsd_cache_csum()` hashes only the leading request header bytes up to `RC_CSUMLEN`, helping distinguish same-`xid` payload mismatches without full payload storage.
- Reply forms: cached results are either status-only (`RC_REPLSTAT`) or copied reply buffers (`RC_REPLBUFF`); oversized or failed encodes fall back to `RC_NOCACHE`.
- Risks: cache key equality ultimately uses `memcmp` over the packed key struct, so struct layout and initialization discipline matter; partial checksuming is intentionally weak and depends on other key fields; memory accounting spans both entry objects and copied reply buffers, so unlink/free ordering must stay correct.
- Study notes: follow the lifecycle `lookup -> INPROG -> update -> DONE -> replay/prune`. The concurrency model is bucket-local spinlocks plus deferred freeing outside the lock; that pattern is the main thing to verify when auditing changes here.
