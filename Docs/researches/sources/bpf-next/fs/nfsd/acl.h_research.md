# Research: sources/bpf-next/fs/nfsd/acl.h

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/acl.h`
- Purpose: Header for NFSD’s NFSv4 ACL conversion/encoding helpers.
- Important symbols/configuration: Declares byte-sizing and who-string helpers plus `nfsd4_get_nfs4_acl`, `nfsd4_acl_to_attr`, and `sort_pacl_range`.
- Dependencies/integration: Used by NFSD NFSv4 ACL implementation and XDR attribute assembly.
- Risks/study notes: This header shows the ACL path is split between opaque `struct nfs4_acl` handling and conversion into `struct nfsd_attrs`; implementation details are elsewhere.
