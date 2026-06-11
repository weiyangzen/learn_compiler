# Research: sources/bpf-next/net/ipv6/sit.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/sit.c`
- Purpose: SIT tunnel driver for IPv6-over-IPv4, plus IPv4-over-IPv4 and optional MPLS-over-IPv4 handling, including classic SIT, ISATAP, and optional 6rd support.
- Important symbols: `struct sit_net` stores per-netns tunnel hash tables and the fallback `sit0`; lookup/linking are handled by `ipip6_tunnel_lookup()`, `ipip6_tunnel_link()`, and `ipip6_tunnel_unlink()`.
- Receive/transmit paths: `ipip6_rcv()` handles IPv6 payloads with spoofing/ECN checks; `sit_tunnel_rcv()` handles IPv4/MPLS payloads; `ipip6_tunnel_xmit()` and `sit_tunnel_xmit__()` build outer IPv4 delivery using cached routes, PMTU logic, encapsulation metadata, and offload handling.
- Configuration surface: supports ioctl control (`SIOC*` tunnel ops, PRL ops, 6rd ops), rtnetlink (`sit_link_ops`), per-device `net_device_ops`, and per-netns fallback tunnel setup in `sit_init_net()`.
- Dependencies: reuses generic `ip_tunnel` infrastructure, XFRM tunnel registration (`sit_handler`, `ipip_handler`, optional `mplsip_handler`), route cache helpers, neighbour lookups for 6to4/ISATAP destination derivation, and optional `CONFIG_IPV6_SIT_6RD`.
- Risks: correctness depends on tunnel hashing and `rtnl`/RCU discipline; spoofing checks are subtle and mix 6rd, NAT exceptions, and ISATAP PRL semantics; changing tunnel keys relinks hash buckets and resets caches; fallback-tunnel behavior is special-cased throughout.
- Study notes: the core mental model is “per-net tunnel registry + shared `ip_tunnel` ops”. Follow `ipip6_tunnel_locate()`, `ipip6_newlink()/changelink()`, and the three receive handlers to understand most behavior.
