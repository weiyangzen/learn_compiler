# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_realm.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_realm.h`
Purpose: route-realm match payload. Important symbol: `xt_realm_info { id, mask, invert; }`. Integration role: matches `skb->dst->tclassid`-style realm metadata; risks/study notes: semantics depend on routing configuration rather than packet headers.
