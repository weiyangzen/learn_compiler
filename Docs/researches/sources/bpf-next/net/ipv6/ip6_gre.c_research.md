# Research: sources/bpf-next/net/ipv6/ip6_gre.c

Source group: `group-004078-eb50c7a0684b`
Grouped report: `Docs/researches/groups/group-004078-eb50c7a0684b_research.md`

## `sources/bpf-next/net/ipv6/ip6_gre.c`
- Purpose: GRE over IPv6 driver, including plain `ip6gre`, `ip6gretap`, and `ip6erspan` devices, RX demux, TX encapsulation, tunnel lookup tables, netlink/rtnl setup, and collect-metadata support.
- Important symbols: `struct ip6gre_net`, tunnel hash tables `tunnels[4][...]`, `ip6gre_tunnel_lookup()`, `ip6gre_tunnel_locate()`, `ip6gre_tunnel_xmit()`, `ip6erspan_tunnel_xmit()`, `ip6gre_err()`, rtnl ops `ip6gre_link_ops` / `ip6gre_tap_ops` / `ip6erspan_tap_ops`.
- Dependencies/config: relies on shared IP tunnel/GRE helpers, IPv6 tunnel routing, ERSPAN helpers, metadata dst, per-net fallback device support, rtnl registration, and protocol registration for `IPPROTO_GRE`.
- Integration role: provides both configured and metadata-driven GRE receive/transmit paths over IPv6, plus userspace control through ioctl and rtnetlink.
- Risks: this is a large, stateful tunnel driver with many modes; lookup precedence across `(remote,local,key)` buckets and fallback devices is subtle; TX collect-metadata paths require valid tunnel metadata and correct AF; ioctl path and rtnetlink path both mutate overlapping tunnel state.
- Study notes: bucket selection uses four specificity classes and XORs address/key hashes; ERSPAN support reuses GRE key as session ID with extra version-specific validation and header generation.
