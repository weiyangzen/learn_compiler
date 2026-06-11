# Research: sources/bpf-next/net/ipv6/ip6_input.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_input.c`
- Purpose: IPv6 receive path from L2 ingress through prerouting, route resolution, local delivery, multicast delivery, and protocol dispatch.
- Important symbols: `ip6_rcv_core()`, `ipv6_rcv()`, `ipv6_list_rcv()`, `ip6_rcv_finish_core()`, `ip6_protocol_deliver_rcu()`, `ip6_input()`, `ip6_mc_input()`, `tcp_v6_early_demux()`.
- Dependencies/config: uses netfilter hooks, early demux (`tcp_v6_early_demux`, `udp_v6_early_demux`), IPv6 extension parsing, xfrm policy checks, raw sockets, multicast routing, route input lookup, and L3 master device redirection.
- Integration role: central ingress orchestrator. It validates headers/addressing rules, trims payload, parses hop-by-hop options, optionally batches route-hinted skbs, and then dispatches to transport or extension-header handlers.
- Risks: correctness depends on many side conditions (`skb->dev`, dst validity, hopopt parsing, exthdr recursion count, tproxy/orphaning semantics); `ip6_extract_route_hint()` only reuses route hints when source-specific routing/custom rules/multipath are absent.
- Study notes: `ip6_protocol_deliver_rcu()` supports recursive resubmission for extension headers and UDP encapsulation style “final protocol returns next protocol”; multicast local-delivery decision is separate from multicast forwarding.
