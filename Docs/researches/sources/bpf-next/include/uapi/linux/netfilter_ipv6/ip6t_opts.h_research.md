# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_opts.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_opts.h`
Purpose: IPv6 destination/hop-by-hop options match ABI. Important symbols: header length, option list array, option count, strictness flags, invert mask. Integration role: matches presence and ordering of option numbers in extension headers; risks/study notes: fixed array size (`16`) caps expression complexity.
