# Research: sources/bpf-next/samples/bpf/xdp_router_ipv4.bpf.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/xdp_router_ipv4.bpf.c`
- Purpose: IPv4 XDP router that consults exact-match, ARP, and LPM route maps to rewrite Ethernet headers and redirect packets out via a devmap.
- Key pieces: `lpm_map` stores prefix routes with source MAC, ifindex, metric, and gateway; `arp_table` maps IPv4 next hops to destination MACs; `exact_match` caches /32 routes with direct ARP info; `tx_port` is the devmap; `xdp_router_ipv4_prog()` handles VLAN stripping, counts stats through shared `rx_cnt`, passes ARP, looks up IPv4 routes, resolves MACs, and redirects.
- Integration/risk/study notes: tightly coupled to `xdp_sample` stats infra and `xdp_router_ipv4_user.c` netlink synchronization; it never decrements IP TTL and only handles IPv4 forwarding; ARP miss on a gateway route intentionally falls back to `XDP_PASS` to let the kernel do neighbor discovery.
