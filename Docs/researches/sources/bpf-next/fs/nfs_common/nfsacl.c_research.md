# Research: sources/bpf-next/fs/nfs_common/nfsacl.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/nfsacl.c`
- Purpose: Encode/decode Solaris-style NFSv3 ACL protocol payloads to and from Linux POSIX ACLs.
- Important symbols/configuration: `nfsacl_encode` / `nfs_stream_encode_acl` serialize ACLs; `nfsacl_decode` / `nfs_stream_decode_acl` parse them; `xdr_nfsace_encode/decode` implement element conversions; `posix_acl_from_nfsacl` normalizes Solaris minimal ACL quirks by sorting and stripping a synthetic mask when appropriate.
- Dependencies/integration: Uses XDR array helpers, POSIX ACL allocation/sorting APIs, kernel UID/GID conversion, and NFS ACL protocol constants.
- Risks/study notes: The minimal-ACL compatibility shim is easy to miss but central: a 3-entry POSIX ACL is encoded as 4 ACEs to satisfy Solaris expectations. Decode path validates IDs and permission bits carefully, but allocation happens lazily during array decode.
