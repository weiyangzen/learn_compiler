# Research: sources/bpf-next/net/ipv6/fou6.c

Source group: `group-004077-40f13aaa4f7d`
Grouped report: `Docs/researches/groups/group-004077-40f13aaa4f7d_research.md`

## `sources/bpf-next/net/ipv6/fou6.c`
- Purpose: IPv6 Foo-over-UDP/GUE tunnel encapsulation support and ICMPv6 error demux for encapsulated traffic.
- Important symbols: `fou6_build_udp()` computes IPv6 UDP checksum and header; `fou6_build_header()` / `gue6_build_header()` wrap generic FOU/GUE builders; `gue6_err()` parses returned ICMPv6 errors and dispatches them to the inner protocol’s `err_handler`; module init registers `ip6_tnl_encap_ops`.
- Dependencies: generic FOU/GUE helpers, IPv6 tunnel encapsulation registry, UDP tunnel support, inet6 protocol table lookup for error handling, gated by `CONFIG_IPV6_FOU_TUNNEL`.
- Integration role: provides the IPv6-specific pieces needed for FOU/GUE tunnel endpoints to build outer UDP headers and propagate ICMP errors back to the tunneled protocol.
- Risks: error parsing has multiple header formats (GUE v0 full header, v1 direct encapsulation); unsupported direct UDP-in-GUE recursion is explicitly rejected; configuration compile guards mean behavior differs sharply when IPv6 FOU is disabled.
- Study notes: the most informative path is `gue6_err()`, since it shows how the tunnel layer recovers the inner protocol context from an ICMPv6 error packet.
