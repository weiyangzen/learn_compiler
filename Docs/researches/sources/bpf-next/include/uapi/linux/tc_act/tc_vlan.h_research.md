# Research: sources/bpf-next/include/uapi/linux/tc_act/tc_vlan.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tc_act/tc_vlan.h`
Purpose: tc VLAN push/pop/modify action ABI. Important symbols: action codes including Ethernet push/pop variants, `struct tc_vlan`, and attrs for VLAN id/protocol/priority and pushed Ethernet src/dst; depends on `<linux/pkt_cls.h>`. Integration role: netlink payload for L2 tag manipulation. Risks/study: semantics differ across push/pop/modify modes, so attr validity is action-dependent.
