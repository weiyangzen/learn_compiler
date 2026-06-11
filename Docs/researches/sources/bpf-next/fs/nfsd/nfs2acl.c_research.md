# Research: sources/bpf-next/fs/nfsd/nfs2acl.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/nfs2acl.c`
- Purpose: implements the NFSACL version 2 side protocol for GETACL/SETACL/GETATTR/ACCESS.
- Important symbols: RPC handlers `nfsacld_proc_getacl()`, `setacl()`, `getattr()`, `access()`; decode/encode helpers; `nfsd_acl_procedures2` service table and `nfsd_acl_version2`.
- Dependencies/configuration: depends on POSIX ACL helpers, `fh_verify`, `fh_getattr`, `nfsd_access`, and ACL XDR helpers like `nfs_stream_decode_acl()` / `nfs_stream_encode_acl()`.
- Integration role: adds the auxiliary NFSACL RPC program for v2 clients, parallel to core NFS procedures.
- Risks: mask validation differs from v3 semantics here: invalid GETACL masks return `nfserr_io`, not `nfserr_inval`. ACL lifetime is manual; handlers rely on release hooks to drop `posix_acl` refs and `svc_fh`.
- Study notes: compare this file with `nfs3acl.c`; they are structurally similar but have slightly different status codes and response formatting.
