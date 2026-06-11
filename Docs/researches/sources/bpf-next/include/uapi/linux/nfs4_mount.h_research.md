# Research: sources/bpf-next/include/uapi/linux/nfs4_mount.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs4_mount.h`
Purpose: userspace-to-kernel mount data struct for NFSv4. Important symbols: `NFS4_MOUNT_VERSION`, `nfs_string`, `nfs4_mount_data`, `NFS4_MOUNT_*` flags. Integration role: legacy mount syscall-style ABI carrying sizing/timeouts, server address, auth flavors, and mount path. Risks/study notes: comments explicitly forbid field reordering/deletion.
