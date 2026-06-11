# Research: sources/bpf-next/include/uapi/linux/nfsacl.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfsacl.h`
Purpose: NFS ACL RPC program/procedure constants. Important symbols: `NFS_ACL_PROGRAM`, `ACLPROC2_*`, `ACLPROC3_*`, ACL mode flags and `NFS_ACL_DEFAULT`. Integration role: userspace/kernel ACL tooling can refer to RPC and flag values consistently. Risks/study notes: strictly constant definitions, but version split between v2/v3 is important.
