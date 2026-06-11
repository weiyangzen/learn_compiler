# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_rt.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_rt.h`
Purpose: IPv6 routing-header match ABI. Important symbols: routing type, segments-left range, flags/invert bits, address hop array. Integration role: filters routing extension headers and listed hops; risks/study notes: address list interpretation depends on strictness flags.
