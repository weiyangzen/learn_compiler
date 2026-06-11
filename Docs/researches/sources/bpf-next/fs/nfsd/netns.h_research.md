# Research: sources/bpf-next/fs/nfsd/netns.h

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/netns.h`
- Purpose: defines the per-network-namespace `struct nfsd_net`, which aggregates most runtime nfsd state.
- Important symbols: export caches (`svc_expkey_cache`, `svc_export_cache`), idmap caches, NFSv4 client/session tables, duplicate reply cache fields, per-net stats counters, localio client tracking, filecache disposal queue, and write verifier state. `nfsd_netns_ready(nn)` is a quick initialization guard.
- Dependencies/configuration: pulls in networking, locking, NFSv4, percpu counter/refcount, siphash, and sunrpc stats types. Several fields are conditional on `CONFIG_NFS_LOCALIO`.
- Integration role: this is the core state container passed implicitly through `net_generic(net, nfsd_net_id)` across export management, filecache, reply cache, NFSv4 state, and admin plumbing.
- Risks: this struct is large and synchronization-dense; comments identify different protection domains (`client_mutex`, `deleg_lock`, `blocked_locks_lock`, `writeverf_lock`). Misunderstanding which lock owns which field would cause subtle cross-feature bugs.
- Study notes: for this subset, pay special attention to members referenced by other visible files: export caches, `fcache_disposal`, `local_clients`, `fh_key`, and counters.
