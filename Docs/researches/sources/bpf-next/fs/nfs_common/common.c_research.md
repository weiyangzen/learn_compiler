# Research: sources/bpf-next/fs/nfs_common/common.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/common.c`
- Purpose: Shared status/errno translation helpers for NFSv2/v3/v4 and LOCALIO.
- Important symbols/configuration: `nfs_stat_to_errno`, `nfs4_stat_to_errno`, and `nfs_localio_errno_to_nfs4_stat` are the exported conversion entry points; tables `nfs_errtbl`, `nfs4_errtbl_common`, `nfs4_errtbl`, and `nfs4_errtbl_localio` encode the mapping policy.
- Dependencies/integration: Used by both client and server/common code to normalize protocol status handling, especially when translating between Linux errno space and on-wire NFSv4 status values.
- Risks/study notes: Mapping policy is intentionally asymmetric: LOCALIO prefers “logical reverse mappings” for errno-to-NFS status and differs from client-side receive mappings. Unknown NFSv4 errors above 10000 are returned as negative raw status for higher-level recovery logic.
