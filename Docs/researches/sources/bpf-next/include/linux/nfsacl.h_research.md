# Research: sources/bpf-next/include/linux/nfsacl.h

Source group: `group-003792-5472d9d177cb`
Grouped report: `Docs/researches/groups/group-003792-5472d9d177cb_research.md`

## `sources/bpf-next/include/linux/nfsacl.h`
- Purpose: NFS ACL encode/decode helpers and sizing limits.
- Key symbols: `NFS_ACL_MAX_ENTRIES`, `NFSACL_MAXWORDS`, `NFSACL_MAXPAGES`, inline `nfsacl_size()`, encode/decode APIs.
- Dependencies/integration: sits between POSIX ACLs and XDR transport for NFS ACL procedures.
- Risks/study notes: sizing macros are important for buffer/page allocation; inline size computation uses conservative minima for ACL entry counts.
