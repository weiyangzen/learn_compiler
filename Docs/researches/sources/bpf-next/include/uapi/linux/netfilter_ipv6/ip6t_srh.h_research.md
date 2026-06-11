# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_srh.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6/ip6t_srh.h`
Purpose: Segment Routing Header match ABI, including revision 1 SID-address matching. Important symbols: extensive `IP6T_SRH_*` match/invert flags, `ip6t_srh`, `ip6t_srh1`; depends on `in6_addr`. Integration role: supports SRv6-aware firewall rules over SRH metadata and previous/next/last SIDs; risks/study notes: revision 1 greatly expands payload size and semantics.
