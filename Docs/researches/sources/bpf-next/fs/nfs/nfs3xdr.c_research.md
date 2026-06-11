# Research: sources/bpf-next/fs/nfs/nfs3xdr.c

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/nfs3xdr.c`
Implements NFSv3 XDR marshalling/unmarshalling, plus optional NFSv3 ACL XDR, and publishes `nfs_version3`/`nfsacl_version3`. Important symbols include filename/path/cookie/fhandle/time encoders, `decode_fattr3()`, WCC/post-op decode helpers, per-procedure encoders/decoders, `nfs3_decode_dirent()` for cached readdir parsing, and the `PROC()`-built `nfs3_procedures[]`. Dependencies are SUNRPC/XDR, page-backed RPC buffers, user namespace ID mapping, `nfsacl` helpers, and NFS common trace hooks. Integration role: protocol codec layer beneath all NFSv3 procedure stubs and ACL extension traffic. Risks/study notes: many replies include weak cache consistency data and optional post-op attributes/handles, so consumers must tolerate partially populated fattrs; read reply decoding tracks `replen` for later header-size tuning; ACL set encoding relies on preallocated space and explicitly `BUG_ON()` encode failures, so malformed internal sizing would be severe.
