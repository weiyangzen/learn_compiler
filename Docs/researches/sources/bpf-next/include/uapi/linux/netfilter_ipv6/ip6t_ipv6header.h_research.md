# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_ipv6header.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_ipv6header.h`
Purpose: match ABI for presence of IPv6 extension headers. Important symbols: `ip6t_ipv6header_info` and `MASK_*` bit constants. Integration role: matches packets based on which extension headers appear. Risks/study notes: compact bitfield ABI; mode semantics live in kernel/userspace tooling.
