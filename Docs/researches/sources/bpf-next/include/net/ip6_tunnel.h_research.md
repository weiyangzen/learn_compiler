# Research: sources/bpf-next/include/net/ip6_tunnel.h

Source group: `group-003834-3d488ba2ccbd`
Grouped report: `Docs/researches/groups/group-003834-3d488ba2ccbd_research.md`

## `sources/bpf-next/include/net/ip6_tunnel.h`
Declares the IPv6 tunnel device shape (`ip6_tnl`), configuration (`__ip6_tnl_parm`), encapsulation-ops ABI, and xmit/recv/control hooks for GRE/IP6 tunnel implementations. Dependencies include generic tunnel support from `ip_tunnels.h`, dst cache, GRO, IPv6 headers, and optional `CONFIG_INET`; integration is through per-encap op registration (`ip6tun_encaps`), RX/TX control routines, MTU handling, and a shared `ip6tunnel_xmit` helper that emits via `ip6_local_out`. Risks are mainly recursion/loop handling, RCU lookup of encap ops, per-packet capability calculation, and GRE-only fields embedded in a generic struct; study the encap-op contract and the transmit helper’s stats/error behavior before reading implementations.
