# Research: sources/bpf-next/net/bridge/br_arp_nd_proxy.c

Source group: `group-004037-9cd33206c466`
Grouped report: `Docs/researches/groups/group-004037-9cd33206c466_research.md`

## `sources/bpf-next/net/bridge/br_arp_nd_proxy.c`
- Purpose: bridge-side ARP proxy/suppression and IPv6 ND suppression/proxy support.
- Important symbols: `br_recalculate_neigh_suppress_enabled()` computes a bridge-global optimization flag from per-port flags. `br_do_proxy_suppress_arp()` and `br_do_suppress_nd()` are the main packet handlers. `br_is_neigh_suppress_enabled()` resolves per-port/per-VLAN suppress state.
- ARP flow: validates ARP shape, suppresses flooding in specific zeronet/self/neighbor-suppress cases, optionally sends proxy ARP replies using `br_arp_send()`, and marks `BR_INPUT_SKB_CB(skb)->proxyarp_replied`.
- ND flow: identifies NS/NA messages with `br_is_nd_neigh_msg()`, suppresses certain floods, checks local IPv6 ownership, looks up neighbors/FDB entries, and can synthesize Neighbor Advertisements via `br_nd_send()`.
- Dependencies: bridge VLAN/FDB internals, ARP and ND neighbor tables, local address lookup on lower and upper devices, skb VLAN tagging helpers.
- Risks/study notes: behavior is feature-flagged and protocol-specific. The control bit `proxyarp_replied` is important integration state for later bridge forwarding logic. IPv4 and IPv6 paths intentionally differ in details like acceptable destination handling and message validation.
