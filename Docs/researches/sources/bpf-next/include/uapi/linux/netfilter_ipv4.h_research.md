# Research: sources/bpf-next/include/uapi/linux/netfilter_ipv4.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_ipv4.h`
Purpose: IPv4-family hook numbers and priorities. Important symbols: `NF_IP_*` hooks for userspace compat, `nf_ip_hook_priorities`, `SO_ORIGINAL_DST`. Integration role: shared ordering constants for iptables/nat/conntrack and socket original-dst retrieval; risks/study notes: priorities are part of hook ordering ABI.
