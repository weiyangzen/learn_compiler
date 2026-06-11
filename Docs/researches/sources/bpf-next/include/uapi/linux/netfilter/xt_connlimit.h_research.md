# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_connlimit.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connlimit.h`
Purpose: match payload for connection count limiting. Important symbols: address mask union, `limit`, flags `INVERT`/`DADDR`, opaque `nf_conncount_data *`. Integration role: counts concurrent connections per masked source/destination; risks/study notes: userspace-visible union differs under `__KERNEL__`, and pointer field is padding only.
