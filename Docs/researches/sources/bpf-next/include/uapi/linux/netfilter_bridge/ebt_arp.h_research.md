# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_arp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_arp.h`
Purpose: bridge ARP match ABI. Important symbols: `EBT_ARP_*` bitmasks, `ebt_arp_info` with opcode/type/IP/MAC masks and invert flags. Integration role: bridge rules can inspect ARP contents without leaving L2 path; risks/study notes: bitmask and invflags reuse the same flag space.
