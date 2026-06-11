# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv6.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv6.h`
Purpose: IPv6-family hook numbers and priorities. Important symbols: `NF_IP6_*` userspace hook defines and `nf_ip6_hook_priorities`. Integration role: shared ordering and hook count for ip6tables, conntrack, nat, and security paths; risks/study notes: like IPv4, priority values are ordering ABI.
