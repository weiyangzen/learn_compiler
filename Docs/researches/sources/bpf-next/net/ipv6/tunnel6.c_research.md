# Research: sources/bpf-next/net/ipv6/tunnel6.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/tunnel6.c`
- Purpose: generic protocol/dispatch layer for IP-in-IPv6 tunnel handlers, supporting IPv6 payloads, IPv4 payloads, and optional MPLS payloads over IPv6.
- Important symbols: global RCU lists `tunnel6_handlers`, `tunnel46_handlers`, `tunnelmpls6_handlers`; registration APIs `xfrm6_tunnel_register()` / `_deregister()` keep handlers sorted by unique `priority`.
- Receive/error paths: `tunnel6_rcv()`, `tunnel46_rcv()`, and `tunnelmpls6_rcv()` pull the minimal inner header, walk the registered handlers, and send ICMPv6 port unreachable if nobody claims the packet; corresponding `*_err()` functions fan out ICMP errors.
- Dependencies: `inet6_add_protocol()`/`inet6_del_protocol()`, XFRM tunnel handler structs, `icmpv6_send()`, and optional `CONFIG_INET6_XFRM_TUNNEL` input-afinfo callback registration.
- Integration role: this is infrastructure, not a concrete tunnel driver. Other modules register `struct xfrm6_tunnel` instances here and receive packets/errors according to family and priority.
- Risks: handler ordering is priority-sensitive and duplicate priorities are rejected; deregistration relies on `synchronize_net()` for RCU safety; unsupported/unhandled traffic is actively answered with ICMPv6 errors.
- Study notes: read `xfrm6_tunnel_register()`, then the three `*_rcv()` functions, then `tunnel6_init()` to understand the whole module.
