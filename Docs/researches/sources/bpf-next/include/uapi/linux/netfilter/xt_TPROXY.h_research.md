# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_TPROXY.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_TPROXY.h`
Purpose: target payloads for transparent proxy redirection. Important symbols: original and v1 structs with mark mask/value, local addr, local port; v1 generalizes to `union nf_inet_addr`. Integration role: rules redirect packets to local sockets while marking for routing; risks/study notes: struct revision matters for IPv6-capable userspace.
