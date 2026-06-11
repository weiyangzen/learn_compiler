# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_ctinfo.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_ctinfo.h`
Purpose: tc action ABI for extracting conntrack-derived DSCP/mark info. Important symbols: empty `struct tc_ctinfo`, `TCA_CTINFO_*` attrs covering action, zone, masks, and stats counters; depends on `<linux/types.h>` and `<linux/pkt_cls.h>`. Integration role: userspace configures conntrack-to-skb metadata transfer through netlink. Risks/study: semantics live in mask/stat attributes, so readers should map each attr carefully.
