# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_conntrack.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_conntrack.h`
Purpose: match payloads for rich conntrack state/tuple matching. Important symbols: state bit macros, extensive `XT_CONNTRACK_*` flag set, three revision structs with addr/port/state/status ranges; depends on `nf_conntrack_tuple_common.h`. Integration role: powers `-m conntrack` by exposing conntrack tuples, status, expires, direction; risks/study notes: revisions change field widths and port-range representation.
