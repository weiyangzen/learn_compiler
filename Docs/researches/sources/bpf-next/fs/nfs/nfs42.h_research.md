# Research: sources/bpf-next/fs/nfs/nfs42.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs42.h`
Header for NFSv4.2 features and helpers under `CONFIG_NFS_V4_2`. It declares copy/offload, allocate/deallocate/zero, layoutstats/layouterror, xattr RPC entry points, and includes `nfs42_files_from_same_server()` plus `nfs42_listxattr_xdrsize()`. Dependencies are NFSv4.2/common NFS types and xattr constants. Integration role: forward declarations and a couple of small utility helpers for v4.2-only call sites. Risks/study notes: `nfs42_listxattr_xdrsize()` intentionally computes a worst-case XDR buffer bound assuming very short attribute names; `nfs42_files_from_same_server()` compares serverowner major IDs rather than pointer identity.
