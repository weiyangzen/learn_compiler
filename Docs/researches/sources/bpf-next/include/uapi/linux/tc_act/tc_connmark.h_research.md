# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_connmark.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_connmark.h`
Purpose: tc action ABI for copying conntrack mark into skb metadata. Important symbols: `struct tc_connmark` with `tc_gen` plus `zone`, `TCA_CONNMARK_*` attributes, and dependencies on `<linux/types.h>`/`<linux/pkt_cls.h>`. Integration role: netlink payload for tc action instances. Risks/study: zone width is fixed `__u16`; attribute numbering stability matters.
