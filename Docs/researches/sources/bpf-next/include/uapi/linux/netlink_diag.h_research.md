# Research: sources/bpf-next/include/uapi/linux/netlink_diag.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netlink_diag.h`
Purpose: netlink socket diagnostic ABI. Important symbols: request/response structs, ring config struct, diag attr enum, `NDIAG_SHOW_*`, `NDIAG_FLAG_*`. Integration role: userspace can dump netlink sockets and ring/membership/config state. Risks/study notes: show flags gate which attrs appear, and some bits are deprecated for userspace.
