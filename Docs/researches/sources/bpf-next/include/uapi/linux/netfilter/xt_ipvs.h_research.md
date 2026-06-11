# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_ipvs.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_ipvs.h`
Purpose: match payload for IPVS connection metadata. Important symbols: bitmask flags for protocol/virtual addr/dir/method/portctl, `xt_ipvs_mtinfo`. Integration role: filters packets associated with IPVS stateful load balancing; risks/study notes: `bitmask` and `invert` jointly control field interpretation.
