# Research: sources/bpf-next/include/net/route.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/route.h`
- Purpose: core IPv4 routing interface, `rtable` definition, flow initialization helpers, route lookup APIs, PMTU/redirect helpers, and assorted inline utilities.
- Important symbols: `struct rtable`, `skb_rtable`, `rt_nexthop`, `inet_sk_init_flowi4`, `ip_route_output*`, `ip_route_input*`, `ip_route_connect`, `ip_route_newports`, `ip4_dst_hoplimit`, `ip_neigh_for_gw`, `ip_rt_put`.
- Dependencies: dst/flow/FIB/ARP/NDISC/inet socket/security/RCU infrastructure.
- Integration role: central header for IPv4 route resolution in output, input, multicast validation, PMTU, redirect, and neighbor resolution paths.
- Risks/study notes: many helpers assume correct skb dst or RCU context; `ip_route_connect` intentionally does a pre-port-allocation lookup then possibly a second lookup; `rtable` packs PMTU lock/value into bitfields.
