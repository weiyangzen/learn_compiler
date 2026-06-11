# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_CT.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_CT.h`
Purpose: target payload for conntrack manipulation/attachment. Important symbols: `XT_CT_*` flag bits, `xt_ct_target_info` and `_v1` with zone/events/helper/timeout plus kernel pointer. Integration role: rules can disable tracking or assign helper/zone/timeout policy; risks/study notes: versioned structs change userspace-visible payload size, and embedded pointer is kernel-private padding.
