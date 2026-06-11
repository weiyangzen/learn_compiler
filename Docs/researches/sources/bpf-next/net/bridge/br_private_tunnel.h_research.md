# Research: sources/bpf-next/net/bridge/br_private_tunnel.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private_tunnel.h`
- Purpose: small private interface for VLAN tunnel metadata handling.
- Important symbols/config: `struct vtunnel_info`, the netlink helpers (`br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, `br_fill_vlan_tunnel_info()`, `br_get_vlan_tunnel_info_size()`), and VLAN-filtering-only tunnel mutation hooks.
- Dependencies/integration/risk notes: bridges `br_netlink.c`, `br_netlink_tunnel.c`, and the unseen VLAN-tunnel implementation. The disabled-feature stubs mostly no-op, so callers depend on higher-level capability checks rather than strong failures here.
