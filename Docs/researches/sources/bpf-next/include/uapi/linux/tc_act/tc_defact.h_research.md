# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_defact.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_defact.h`
Purpose: generic “default action” tc action ABI, typically used for BPF direct-action plumbing. Important symbols: `struct tc_defact { tc_gen; }` and `TCA_DEF_*` attrs including optional `DATA`; depends on `<linux/pkt_cls.h>`. Integration role: minimal netlink envelope for generic action instances. Risks/study: behavior is mostly defined elsewhere; this header is thin ABI glue.
