# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_connbytes.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_connbytes.h`
Purpose: match payload for per-connection byte/packet counters. Important symbols: `xt_connbytes_what`, `xt_connbytes_direction`, `xt_connbytes_info` with aligned 64-bit range. Integration role: matches conntrack packet/byte/avgpkt values by direction; risks/study notes: alignment macros matter for 32/64-bit userland compatibility.
