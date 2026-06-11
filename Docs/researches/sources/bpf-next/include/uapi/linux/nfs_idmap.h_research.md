# Research: sources/bpf-next/include/uapi/linux/nfs_idmap.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/nfs_idmap.h`
Purpose: userspace idmapper message ABI for UID/GID ↔ name conversion. Important symbols: name size, type/conversion/status constants, `struct idmap_msg`. Integration role: rpc.idmapd-like components exchange fixed-format requests/results with kernel. Risks/study notes: status is bitwise and message payload is a single fixed-size name buffer.
