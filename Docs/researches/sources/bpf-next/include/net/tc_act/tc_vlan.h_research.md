# Research: sources/bpf-next/include/net/tc_act/tc_vlan.h

Source group: `group-003840-044f957080f1`
Grouped report: `Docs/researches/groups/group-003840-044f957080f1_research.md`

## `sources/bpf-next/include/net/tc_act/tc_vlan.h`
Purpose: tc action state for VLAN push/pop/modify operations, including optional L2 source/destination rewrite on push. Important symbols: `tcf_vlan_params`, accessors `tcf_vlan_action()/push_vid()/push_proto()/push_prio()`, and `tcf_vlan_push_eth()`. Dependencies/integration: tc action core plus UAPI VLAN action defs; reads are RCU-protected. Risks/study notes: `tcf_vlan_push_eth()` performs two separate dereferences inside one RCU read-side critical section; that is safe for object lifetime but not for atomic multi-field snapshot semantics across updates.
