# Research: sources/bpf-next/include/uapi/linux/nfs_mount.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs_mount.h`
Purpose: legacy NFSv2/v3 mount data ABI. Important symbols: `NFS_MOUNT_VERSION`, `nfs_mount_data`, many `NFS_MOUNT_*` flags, includes of `nfs2.h`/`nfs3.h` for filehandle structs. Integration role: mount helpers pass server/socket/rootfh/tuning/security data into kernel. Risks/study notes: explicit compatibility warning means field order and version gating are part of the ABI contract.
