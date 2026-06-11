# Research: sources/bpf-next/net/ipv4/netfilter.c

Source group: `group-004067-8dcc784082e9`
Grouped report: `Docs/researches/groups/group-004067-8dcc784082e9_research.md`

## `sources/bpf-next/net/ipv4/netfilter.c`
- Purpose: IPv4-specific netfilter routing helpers.
- Important symbols: `ip_route_me_harder()` redoes IPv4 routing after packet mutation, updates `skb->dst`, optionally re-runs XFRM lookup, and ensures sufficient L2 headroom; `nf_ip_route()` is a small helper that resolves a route for a generic `flowi`.
- Dependencies: routing (`ip_route_output_key`), flow dissection (`fib4_rules_early_flow_dissect`), XFRM session decode/lookup, skb dst management, and IPv4 header parsing.
- Integration role: `iptable_mangle` and NAT/mangle targets rely on `ip_route_me_harder()` when they alter addresses/TOS/mark and need the packet rerouted consistently.
- Risks: route recalculation uses current packet header state, so targets that partially mutate packet metadata must leave it internally consistent first; XFRM can replace the destination after routing, changing final egress semantics.
- Study notes: this file is small but operationally important because policy-routing and transformed packets depend on it after netfilter rewrites.
