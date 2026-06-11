# Research: sources/bpf-next/fs/nfsd/Kconfig

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfsd/Kconfig`
- Purpose: Kconfig surface for the in-kernel NFS server and its optional protocol/features.
- Important symbols/configuration: `NFSD` selects core server dependencies and `NFS_COMMON`; `NFSD_V2`, `NFSD_V3_ACL`, `NFSD_V4`, pNFS layout toggles (`BLOCKLAYOUT`, `SCSILAYOUT`, `FLEXFILELAYOUT`), inter-server copy (`NFSD_V4_2_INTER_SSC`), security labels, legacy client tracking, and experimental `NFSD_V4_POSIX_ACLS`.
- Dependencies/integration: Drives what object files the `fs/nfsd/Makefile` builds and which shared/common helpers are available.
- Risks/study notes: Several options are explicitly deprecated or experimental. `NFSD_V4` pulls in `GRACE_PERIOD` and SSC helper support, which explains why common code in `fs/nfs_common` is compiled for both client and server paths.
