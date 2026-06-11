# Research: sources/bpf-next/fs/nfsd/localio.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/localio.c`
- Purpose: supports “LOCALIO”, allowing local NFS clients to bypass the network stack and resolve NFS filehandles directly to `nfsd_file` objects.
- Important symbols: `nfsd_open_local_fh()` is the core bridge from `nfs_fh` to `nfsd_file`; `nfsd_localio_ops_init()` installs `nfsd_localio_ops` into global `nfs_to`. The file also defines a hidden RPC program with `LOCALIOPROC_UUID_IS_LOCAL`.
- Dependencies/configuration: depends on `nfsd_file_acquire_local()`, `svcauth_map_clnt_to_svc_cred_local()`, `nfsd_net_try_get()/put()`, and `nfs_uuid_is_local()`. It uses RCU and cmpxchg to cache a per-caller `nfsd_file`.
- Integration role: cross-subsystem glue between nfsd, local NFS client code, and the hidden localio RPC service used for locality checks and direct file access.
- Risks: the comment explicitly warns about security implications since this path bypasses connection-based authorization and reaches across net/filesystem namespaces. Lifetime handling is delicate: both net and file references are manipulated around the `pnf` cache slot, with retry logic if another thread wins installation.
- Study notes: there are two separate concerns here: the filehandle-to-file fast path and the UUID locality RPC mini-protocol.
