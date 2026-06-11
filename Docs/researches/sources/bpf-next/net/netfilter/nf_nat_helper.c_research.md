# Research: sources/bpf-next/net/netfilter/nf_nat_helper.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_helper.c`
- Purpose: shared NAT-helper utilities for in-payload address/port rewriting and expectation-following behavior.
- Important symbols: `__nf_nat_mangle_tcp_packet()`, `nf_nat_mangle_udp_packet()`, `nf_nat_follow_master()`, `nf_nat_exp_find_port()`, internal `mangle_contents()`, `enlarge_skb()`.
- Dependencies: skbuff linearization/expansion, checksum recalculation, conntrack seqadj, helper expectations, NAT core.
- Integration role: reusable substrate called by protocol-specific NAT helpers like FTP, IRC, and Amanda.
- Risks: packet length changes must update IP/IPv6 and TCP/UDP checksums correctly; TCP helper path optionally updates sequence adjustment state when payload length changes.
- Study notes: this file is the common “payload surgery” layer; protocol helpers mainly supply offsets, match lengths, and replacement strings.
