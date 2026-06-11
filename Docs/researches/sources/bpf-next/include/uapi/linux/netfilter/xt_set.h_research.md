# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_set.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_set.h`
Purpose: xtables interface to ipset membership/add/delete/map operations across multiple revisions. Important symbols: `xt_set_info_v0`, `xt_set_info`, revisioned match/target structs through v4, flags like `IPSET_SRC/DST/MATCH_INV`; depends on `ip_set.h`. Integration role: bridges firewall rules to ipset object IDs and counter matching; risks/study notes: revisions add dimensions, counters, mapping, and timeout fields while preserving older layouts.
