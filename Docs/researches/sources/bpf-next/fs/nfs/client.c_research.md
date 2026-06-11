# Research: sources/bpf-next/fs/nfs/client.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/client.c`
- Purpose: core NFS client/server object lifecycle: version registration, shared `nfs_client` matching/allocation, RPC client setup, server record creation/cloning, fsinfo probing, list registration, and `/proc` reporting.
- Important symbols: `find_nfs_version()`, `nfs_alloc_client()`, `nfs_get_client()`, `nfs_create_rpc_client()`, `nfs_init_server_rpcclient()`, `nfs_create_server()`, `nfs_clone_server()`, `nfs_alloc_server()`, `nfs_free_server()`, and `nfs_clients_init()/exit()`.
- Dependencies: SUNRPC transport/client layers, net namespaces, sysfs/procfs plumbing, lockd/NLM for v2/v3, optional pNFS/delegation/backchannel support under `CONFIG_NFS_V4`, and mount context structures.
- Integration role: this is the central constructor/destructor and sharing layer for nearly all NFS client-side state; many higher-level modules depend on the invariants it establishes for `nfs_client`, `nfs_server`, and their lists.
- Risks: `nfs_alloc_server()` allocates a sysfs ID with `ida_alloc()` and, if `nfs_alloc_iostats()` then fails, frees `server` without calling `ida_free()`, which looks like an ID leak; client matching/waiting is concurrency-heavy and depends on `cl_cons_state` barriers (`smp_wmb`, `smp_rmb`) for safe publication.
- Study notes: client sharing keys include RPC version ops, protocol, minorversion, DS-vs-normal role, full address set, and xprtsec policy; procfs output distinguishes shared clients (`servers`) from mounted superblocks (`volumes`).
