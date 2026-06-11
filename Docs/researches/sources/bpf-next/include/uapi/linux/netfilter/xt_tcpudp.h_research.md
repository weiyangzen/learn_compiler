# Research: sources/bpf-next/include/uapi/linux/netfilter/xt_tcpudp.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter/xt_tcpudp.h`
Purpose: shared TCP/UDP match ABI. Important symbols: `xt_tcp`, `xt_udp`, inverse flag masks for ports/flags/options. Integration role: core port/protocol matching structures reused by IPv4 and IPv6 frontends; risks/study notes: port numbers are host byte order by historical ABI.
