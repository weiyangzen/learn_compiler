# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nat.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_nat.h`
Purpose: bridge NAT target payload. Important symbols: `NAT_ARP_BIT`, `ebt_nat_info`, target-name macros `snat`/`dnat`. Integration role: rewrites destination/source MAC at bridge layer; risks/study notes: target integer again carries verdict semantics.
