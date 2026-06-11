# Research: sources/bpf-next/include/uapi/linux/nfs_fs.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs_fs.h`
Purpose: NFS filesystem defaults and debugging flags. Important symbols: default UDP/TCP timeouts/retrans, attribute-cache defaults, flush strategy constants, `NFSDBG_*`. Integration role: shared userspace/kernel constants for mount defaults, writeback semantics, and debug controls. Risks/study notes: uses `HZ` from included kernel headers indirectly; consumers need matching kernel definitions.
