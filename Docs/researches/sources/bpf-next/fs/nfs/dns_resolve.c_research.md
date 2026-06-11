# Research: sources/bpf-next/fs/nfs/dns_resolve.c

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/dns_resolve.c`
- Purpose: resolves NFS hostnames to socket addresses, with two build-time implementations.
- `CONFIG_NFS_USE_KERNEL_DNS` path: `nfs_dns_resolve_name()` is a thin wrapper around `dns_query()` and `rpc_pton()`. It is simple, synchronous, and has minimal local state.
- Non-kernel-DNS path: implements a SunRPC cache-backed DNS resolver using `struct nfs_dns_ent`, `cache_detail`, per-net namespace registration, rpc_pipefs upcalls, and text-based cache parsing/show helpers.
- Important symbols: `nfs_dns_resolve_name()`, `nfs_dns_resolver_init()/destroy()`, `nfs_dns_resolver_cache_init()/destroy()`, `nfs_dns_parse()`, `nfs_dns_lookup()/update()`, `rpc_pipefs_event()`, `nfs4_dns_resolver_ops`.
- Dependencies/integration: relies on SunRPC cache infrastructure, rpc_pipefs, network namespaces (`nfs_net_id`), `rpc_pton()/rpc_ntop()`, and optional userspace-assisted cache fills through `nfs_cache_upcall()`.
- Risks: cache mode has multiple states (`VALID`, `NEGATIVE`, `PENDING`, expiry/flush handling), so stale or failed upcalls can surface as timeout/ENOENT/ESRCH translations. Parsing is line/text protocol based and rejects malformed TTL/input.
- Study notes: contrast the two compile-time modes; the non-kernel-DNS path is more about cache orchestration than DNS resolution logic itself.
