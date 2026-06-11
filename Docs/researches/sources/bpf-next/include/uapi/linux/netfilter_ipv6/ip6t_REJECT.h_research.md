# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_REJECT.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_REJECT.h`
Purpose: IPv6 reject target ABI. Important symbols: `enum ip6t_reject_with`, `ip6t_reject_info`. Integration role: chooses ICMPv6 or TCP reset rejection behavior; risks/study notes: stored as `__u32`, not enum-typed field width-sensitive layout.
