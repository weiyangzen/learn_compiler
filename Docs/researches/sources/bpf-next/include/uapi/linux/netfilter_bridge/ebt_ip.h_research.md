# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip.h`
Purpose: bridge match ABI for IPv4 payloads. Important symbols: field bitmasks, `ebt_ip_info` unions for ports/ICMP/IGMP. Integration role: ebtables can inspect embedded IPv4 headers while staying in bridge tables; risks/study notes: union interpretation depends on `protocol` and `bitmask`.
