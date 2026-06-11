# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip6.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge/ebt_ip6.h`
Purpose: bridge match ABI for IPv6 payloads. Important symbols: IPv6 address fields, tclass/protocol masks, unions for ports/ICMPv6, `ebt_ip6_info`. Integration role: analogous to `ebt_ip.h` for IPv6 bridge filtering; risks/study notes: protocol-specific union decoding is required.
