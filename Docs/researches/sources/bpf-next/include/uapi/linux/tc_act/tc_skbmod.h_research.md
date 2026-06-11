# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_skbmod.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_skbmod.h`
Purpose: tc skb L2 modification action ABI. Important symbols: `SKBMOD_F_*` bitmask, `struct tc_skbmod { tc_gen; __u64 flags; }`, and attrs for DMAC/SMAC/ETYPE; depends on `<linux/pkt_cls.h>`. Integration role: userspace specifies Ethernet header changes through tc. Risks/study: 64-bit flags leave room for extension; attribute presence and flags must stay consistent.
