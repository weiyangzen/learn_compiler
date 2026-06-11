# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_frag.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_frag.h`
Purpose: IPv6 fragment-header match ABI. Important symbols: ID range, hdrlen, flag bits (`FST`,`MF`,`NMF`), invert mask. Integration role: matches fragmentation metadata in IPv6 extension headers; risks/study notes: not all `flags` have matching invert bits.
