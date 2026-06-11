# Research: sources/bpf-next/fs/nfsd/nfs3acl.c

Source group: `group-003617-c93f6f50beb2`
Grouped report: `Docs/researches/groups/group-003617-c93f6f50beb2_research.md`

## `sources/bpf-next/fs/nfsd/nfs3acl.c`
- Purpose: implements the NFSACL version 3 side protocol for GETACL and SETACL.
- Important symbols: `nfsd3_proc_getacl()`, `nfsd3_proc_setacl()`, XDR decode/encode helpers, procedure table `nfsd_acl_procedures3`, and version descriptor `nfsd_acl_version3`.
- Dependencies/configuration: same ACL/VFS dependencies as `nfs2acl.c`, but uses NFSv3 filehandle/XDR helpers (`svcxdr_decode_nfs_fh3`, `svcxdr_encode_post_op_attr` style encoding).
- Integration role: auxiliary ACL program for NFSv3 clients, complementing the main `nfs3proc.c` service table.
- Risks: unlike the v2 handler, `setacl` does not fetch post-set attrs itself; encoding returns post-op attrs from the stored fh state. Invalid masks are rejected during decode and return generic XDR failure rather than reaching the procedure.
- Study notes: there is no ACCESS/GETATTR subprogram here; v3 ACL RPC is smaller than the v2 variant in this tree.
