# Research: sources/bpf-next/include/net/netfilter/nf_nat_helper.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_nat_helper.h`
Declares helper APIs for application-level NAT payload rewriting and expected-connection tracking: TCP/UDP mangle helpers, `nf_nat_follow_master()`, and expected-port allocation. The main study point is that `nf_nat_mangle_tcp_packet()` is just the `adjust=true` wrapper, so sequence/checksum adjustment semantics live in the underlying implementation.
