# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_addrtype.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_addrtype.h`
Purpose: match payload for route-address-type classification. Important symbols: invert/limit flags, shifted `XT_ADDRTYPE_*` masks, v0 and v1 info structs. Integration role: matches LOCAL/MULTICAST/BROADCAST/etc. address types, optionally interface-limited; risks/study notes: v0 used separate invert fields, v1 folds behavior into flags.
