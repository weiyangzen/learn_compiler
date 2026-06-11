# Research: sources/bpf-next/net/ipv4/ip_gre.c

Source group: `group-004065-7d98b028d420`
Grouped report: `Docs/researches/groups/group-004065-7d98b028d420_research.md`

## `sources/bpf-next/net/ipv4/ip_gre.c`
- Purpose: IPv4 GRE tunnel driver covering plain GRE, `gretap`, and ERSPAN, including receive demux, transmit encapsulation, netlink configuration, and per-net tunnel registries.
- Important symbols: `gre_rcv()` parses GRE and dispatches to `ipgre_rcv()` or `erspan_rcv()`; `__gre_xmit()` builds GRE headers and calls generic tunnel transmit; `ipgre_xmit()`, `gre_tap_xmit()`, and `erspan_xmit()` are device transmit entry points; `ipgre_tunnel_ctl()` and netlink parameter parsers translate user config into `ip_tunnel` state.
- Configuration model: supports fixed-endpoint tunnels and `collect_md` flow-based tunnels; ERSPAN versions 0/1/2 have different header rules and metadata validation; optional UDP encapsulation is set up through `ip_tunnel_encap_setup()`.
- Dependencies and integration: deeply tied to generic `ip_tunnel` helpers, GRE header helpers, metadata dst, rtnetlink link ops, ICMP error propagation, multicast join/leave support under `CONFIG_NET_IPGRE_BROADCAST`, and conditional IPv6 ICMP-to-ICMPv6 translation.
- Risks: GRE/IP-tunnel flag translation is easy to get wrong; collect-metadata mode imposes constraints on link type and netlink attrs; offload/GSO support is reduced when sequence or checksum+encap combinations are active; receive-side matching depends on outer addresses, device, flags, and key.
- Study notes: the file multiplexes three related device families but keeps most heavy lifting in shared tunnel code; `gretap_fb_dev_create()` shows the internal path for creating an unrestricted flow-based GRE tap device.
