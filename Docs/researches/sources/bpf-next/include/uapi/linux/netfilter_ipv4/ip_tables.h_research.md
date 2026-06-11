# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4/ip_tables.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4/ip_tables.h`
Purpose: core iptables IPv4 rule/table ABI. Important symbols: `ipt_ip`, flag/invert masks, `ipt_entry`, control socket options, `ipt_getinfo/replace/get_entries`, ICMP match struct, `ipt_get_target`; depends on `x_tables.h` and IPv4 hook constants. Integration role: canonical binary format for IPv4 rules with xt matches and targets; risks/study notes: comments explicitly define host/network byte order and require zeroed padding.
