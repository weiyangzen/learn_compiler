# Research: sources/bpf-next/net/netfilter/nf_nat_proto.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_proto.c`
- Purpose: packet-level NAT manipulation routines for L4 protocols plus IPv4/IPv6 NAT hook wrappers and registration helpers.
- Important symbols: `nf_nat_manip_pkt()`, `nf_nat_csum_recalc()`, `nf_nat_icmp_reply_translation()`, `nf_nat_icmpv6_reply_translation()`, `nf_nat_ipv4_register_fn()/unregister_fn()`, `nf_nat_ipv6_register_fn()/unregister_fn()`, `nf_nat_inet_register_fn()/unregister_fn()`.
- Protocol support: TCP, UDP, SCTP, ICMP, ICMPv6, GRE; includes checksum update helpers for IPv4/IPv6 and routing/XFRM fixups when NAT changes addresses or ports.
- Dependencies: NAT core, conntrack, routing, XFRM, IPv6 extension-header parsing, netfilter hook API.
- Integration role: this is the per-packet mutation engine and canonical IPv4/IPv6 hook plumbing used by higher-level NAT modules.
- Risks: checksum/update logic is protocol- and family-specific; local input/output paths must repair stale early-demux sockets or routes after NAT; ICMP error translation mutates inner and outer packets.
- Study notes: separate “tuple chosen” from “packet rewritten”; the latter lives here.
