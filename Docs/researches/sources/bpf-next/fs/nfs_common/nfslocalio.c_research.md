# Research: sources/bpf-next/fs/nfs_common/nfslocalio.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/nfslocalio.c`
- Purpose: Shared LOCALIO infrastructure that lets NFS client and NFSD cooperate to bypass normal RPC I/O when client and server are local.
- Important symbols/configuration: `nfs_uuid_*` manages per-client UUID lifecycle and locality discovery; `nfs_open_local_fh` / `nfs_close_local_fh` manage cached NFSD file handles; `nfs_localio_enable_client/disable_client` emit trace events; global `nfs_to` is the NFSD operations vector and `nfs_uuids` is the global UUID registry.
- Dependencies/integration: Couples NFS clients, NFSD modules, auth domains, network namespaces, RCU, and module refs. It relies on `nfsd_net_try_get`, `nfsd_open_local_fh`, and related callbacks supplied by the NFSD side.
- Risks/study notes: Lifetime and lock ordering are the core complexity: `nfs_uuid->lock`, global `nfs_uuids_lock`, and per-net local-client locks must be respected. The code intentionally uses RCU-visible NULLing to coordinate concurrent file closure and client teardown.
