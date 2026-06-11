# Research: sources/bpf-next/include/uapi/linux/netfilter_arp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_arp.h`
Purpose: ARP-family hook numbering for netfilter. Important symbols: `NF_ARP`, `NF_ARP_IN/OUT/FORWARD`, `NF_ARP_NUMHOOKS`. Integration role: underpins arp_tables hook arrays and policy positions; risks/study notes: PF_ARP absence is encoded as `NF_ARP 0`.
