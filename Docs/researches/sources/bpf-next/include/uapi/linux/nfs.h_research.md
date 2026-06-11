# Research: sources/bpf-next/include/uapi/linux/nfs.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs.h`
Purpose: common NFS protocol constants and status codes spanning v2/v3/v4. Important symbols: program/port numbers, path/name/filehandle limits, `enum nfs_stat`, `enum nfs_ftype`. Integration role: shared base constants for client/server/userland tools and mount ABIs. Risks/study notes: status enum intentionally mixes versions; comments call out which codes belong to which protocol version.
