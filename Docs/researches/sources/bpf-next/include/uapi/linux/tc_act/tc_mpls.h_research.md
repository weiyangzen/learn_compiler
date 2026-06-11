# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_mpls.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_mpls.h`
Purpose: tc MPLS action ABI. Important symbols: action codes `POP/PUSH/MODIFY/DEC_TTL/MAC_PUSH`, `struct tc_mpls`, and attrs for protocol, label, TC, TTL, and BOS; depends on `<linux/pkt_cls.h>`. Integration role: netlink schema for rewriting or removing/adding MPLS headers. Risks/study: comments constrain field widths logically (20-bit label, 3-bit TC, nonzero TTL) even though attrs use larger scalar types.
