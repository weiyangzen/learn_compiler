# Research: sources/bpf-next/fs/nfsd/nfsctl.c

Source group: `group-003621-e621f6c7ea4b`
Grouped report: `Docs/researches/groups/group-003621-e621f6c7ea4b_research.md`

## `sources/bpf-next/fs/nfsd/nfsctl.c`
- Purpose: implements the control plane for in-kernel `nfsd`: the `nfsd` pseudo-filesystem, transaction-style writes/reads under that fs, proc export listing compatibility, generic netlink handlers, per-netns lifecycle, and module init/exit glue.
- Important symbols: `write_op[]` maps inode numbers to control handlers; `nfsctl_transaction_write/read()` provide `simple_transaction` semantics; `write_threads`, `write_pool_threads`, `write_versions`, `write_ports`, `write_maxblksize`, and v4-only time/grace/recovery handlers are the main admin entrypoints.
- Filesystem integration: `nfsd_fill_super()` creates files like `exports`, `threads`, `versions`, `portlist`, `max_block_size`, `clients/`; `nfsd_mkdir`, `_nfsd_symlink`, `nfsdfs_create_files`, `nfsd_client_mkdir/rmdir` support dynamic debug/client directories referenced elsewhere by `struct nfsdfs_client`.
- Netlink integration: `nfsd_nl_*_set/get_doit` exposes thread counts, protocol versions, listeners, pool mode, and live RPC status. `nfsd_nl_rpc_status_get_dumpit()` walks `sv_pools[*].sp_all_threads` under RCU and uses `rq_status_counter` acquire/recheck logic to avoid torn request snapshots.
- Per-netns lifecycle: `nfsd_net_init()` initializes export/idmap/stat/state support, version bitmaps, lease defaults, counters, siphash seed, and localio lists; `nfsd_net_exit()` frees sensitive FH key material and tears down export/idmap/proc state; `nfsd_net_ops` registers this as a pernet subsystem.
- Concurrency/configuration: most mutable server state is serialized by `nfsd_mutex`; several setters reject changes while `nn->nfsd_serv` or active threads exist (`-EBUSY`). Behavior is heavily gated by `CONFIG_NFSD_V4`, `CONFIG_NFSD_LEGACY_CLIENT_TRACKING`, `CONFIG_PROC_FS`, `CONFIG_SUNRPC_GSS`, `CONFIG_NFS_LOCALIO`.
- Risks: many user-facing controls parse ad hoc text (`qword_get`, `get_int`, `sscanf`), so malformed input handling and newline requirements matter; listener replacement logic in `nfsd_nl_listener_set_doit()` is careful but complex; write handlers often depend on server-down preconditions that callers must respect.
- Study notes: this file is the best map of externally visible management knobs. Follow calls into `nfsd_svc`, `nfsd_vers`, `svc_xprt_*`, `nfsd4_*`, and `netns.h` to understand how admin commands affect runtime server objects.
