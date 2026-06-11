# Research: sources/bpf-next/net/ipv6/ip6_tunnel.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ip6_tunnel.c`
- Purpose: generic IPv6 tunnel netdevice implementation (`ip6tnl`), supporting IPv6-in-IPv6, IPv4-in-IPv6, and optionally MPLS-in-IPv6, with both configured endpoints and metadata mode.
- Important symbols:
  - Per-net registry is `struct ip6_tnl_net`; lookup/link/unlink live in `ip6_tnl_lookup`, `ip6_tnl_bucket`, `ip6_tnl_link`, `ip6_tnl_unlink`.
  - Rx path: `ipxip6_rcv` finds the tunnel, applies XFRM/policy and address checks, pulls the outer header, optionally builds metadata dst, then `__ip6_tnl_rcv` decapsulates and hands to GRO.
  - Tx path: `ip6_tnl_xmit` does route lookup/cache use, PMTU enforcement, headroom expansion, encapsulation, optional encap-limit TLV insertion, and final `ip6tunnel_xmit`.
  - `ipxip6_tnl_xmit` derives outer flow/DSCP/ECN policy from tunnel parameters or metadata and maps ICMP/PTB errors back to the inner protocol.
  - Control plane: ioctl path (`ip6_tnl_siocdevprivate`) and rtnetlink path (`ip6_tnl_newlink`, `ip6_tnl_changelink`, `ip6_tnl_fill_info`).
- Dependencies/integration:
  - Depends on XFRM tunnel registration, rtnl link ops, per-net setup, dst cache, GRO cells, netlink tunnel attrs, DSCP/ECN helpers, and shared tunnel helpers in `net/ip_tunnels.h`.
  - Supports encapsulation plugins via `ip6_tnl_encap_add_ops` / `ip6_tnl_encap_setup`.
- Risks:
  - Tunnel selection precedence is nontrivial: exact match, wildcard local/remote, collect-metadata, then fallback device.
  - PMTU/headroom math includes L2 type, outer IPv6, encap headers, tunnel headers, and optional encap-limit TLV; mistakes can surface as hard-to-debug drops.
  - Metadata mode and cache mode are intentionally different; mixing them incorrectly would break route or encapsulation semantics.
- Study notes: the clean split is registry/control-plane, decap path, then encap path. Follow `ip6_tnl_link_config` to see how parameters become device flags/MTU/flow template.
