# Research: sources/bpf-next/net/ipv6/ip6_udp_tunnel.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ip6_udp_tunnel.c`
- Purpose: small IPv6 UDP-tunnel support helpers for creating kernel UDP6 sockets, building outer UDP+IPv6 headers, and performing IPv6 route lookup for UDP-based tunnels.
- Important symbols:
  - `udp_sock_create6` creates/binds/connects an IPv6 UDP socket and applies v6-only, bind-to-device, and checksum policy from `udp_port_cfg`.
  - `udp_tunnel6_xmit_skb` prepends UDP and IPv6 headers, computes UDPv6 checksum via `udp6_set_csum`, then transmits with `ip6tunnel_xmit`.
  - `udp_tunnel6_dst_lookup` builds a `flowi6` from tunnel key + UDP ports + DS field, consults optional dst cache, and resolves the route through `ip6_dst_lookup_flow`.
- Dependencies/integration:
  - Uses shared UDP tunnel abstractions (`udp_port_cfg`, `ip_tunnel_key`, `dst_cache`) and IPv6 routing/output helpers from the broader tunnel stack.
- Risks:
  - Route loop check is explicit (`dst_dev(dst) == dev`); callers must handle `-ELOOP`.
  - Checksum behavior is caller-configurable and easy to misuse if peer expectations differ.
- Study notes: this file is a support layer, not a full device implementation; its semantics are mostly determined by its callers in higher-level UDP tunnel drivers.
