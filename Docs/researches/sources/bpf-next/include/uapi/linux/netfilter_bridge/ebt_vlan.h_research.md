# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_vlan.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_vlan.h`
Purpose: bridge VLAN match ABI. Important symbols: ID/prio/encap bits, `ebt_vlan_info`. Integration role: filters 802.1Q-tagged frames by VID, PCP, encapsulated EtherType; risks/study notes: comments encode valid ranges and invert semantics.
