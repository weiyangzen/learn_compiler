# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6_tables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6_tables.h`
Purpose: core ip6tables rule/table ABI. Important symbols: `ip6t_ip6`, flag/invert masks, `ip6t_entry`, standard/error entry initializers, control socket options, ICMPv6 match struct, `ip6t_get_target`; depends on `x_tables.h`. Integration role: canonical binary format for IPv6 tables with xt matches/targets; risks/study notes: protocol semantics are subtler because extension headers affect `proto` matching.
