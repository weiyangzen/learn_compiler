# Research: sources/bpf-next/fs/nfs_common/nfs_ssc.c

Source group: `group-003616-881dd5a7eeda`
Grouped report: `Docs/researches/groups/group-003616-881dd5a7eeda_research.md`

## `sources/bpf-next/fs/nfs_common/nfs_ssc.c`
- Purpose: Registration hub for server-side SSC helpers to reach client-side NFS operations.
- Important symbols/configuration: Global `nfs_ssc_client_tbl` holds installed ops; `nfs42_ssc_register/unregister` manage NFSv4.2 client SSC ops; `nfs_ssc_register/unregister` manage generic NFS client ops, compiling to no-ops when `CONFIG_NFS_V4_2` is absent.
- Dependencies/integration: Bridges NFSD server-to-server copy support and client modules without forcing a static module dependency.
- Risks/study notes: Registration is pointer assignment only; there is no locking here, so callers rely on module load/unload ordering and higher-level synchronization.
