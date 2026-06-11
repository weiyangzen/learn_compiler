# Research: sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_port.c

Source group: `group-004103-4efeeab46bdd`
Grouped report: `Docs/researches/groups/group-004103-4efeeab46bdd_research.md`

## `sources/bpf-next/net/netfilter/ipset/ip_set_bitmap_port.c`
- Purpose: implements `bitmap:port`, a fixed-range port set with optional extensions, usable across IPv4/IPv6 packet parsing.
- Important symbols/configuration:
  - `struct bitmap_port` stores first/last port, element count, membership bitmap, and extensions.
  - Port extraction helpers: local `ip_set_get_ip_port()` wraps `ip_set_get_ip4_port()` / `ip_set_get_ip6_port()` and restricts matching to TCP/UDP.
  - ADT entry points: `bitmap_port_kadt()` parses packet L4 ports, `bitmap_port_uadt()` handles port or port-range netlink input.
  - Creation path: `bitmap_port_create()` requires both `PORT` and `PORT_TO`.
- Dependencies/integration:
  - Built on the shared bitmap template.
  - Depends on `ip_set_getport.c` helpers for safe skb parsing.
  - `family = NFPROTO_UNSPEC`, so the set itself is not tied to IPv4 vs IPv6.
- Risks/constraints:
  - Packet-side matching rejects non-TCP/UDP traffic even though helper code can parse ICMP encodings elsewhere.
  - Range is dense: memory scales with the full port interval, not occupancy.
  - User input enforces network-order netlink attributes for ports.
- Study notes: this file shows how `ipset` decouples set storage family (`NFPROTO_UNSPEC`) from per-packet family parsing in `opt->family`.
