# Research: sources/bpf-next/net/ethtool/tunnels.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/ethtool/tunnels.c`
- Purpose: serves UDP tunnel offload table information for devices through ethtool netlink, including static IANA VXLAN exposure.
- Important symbols: `ethnl_tunnel_info_reply_size()`, `ethnl_tunnel_info_fill_reply()`, `ethnl_tunnel_info_doit()`, dump helpers, and the `static_assert` mappings between ethtool tunnel type enum values and kernel `UDP_TUNNEL_TYPE_*` bit positions.
- Dependencies/integration: uses `struct udp_tunnel_nic_info`, `udp_tunnel_nic_dump_size()`, `udp_tunnel_nic_dump_write()`, ethtool bitset helpers, and VXLAN constants.
- Risks/study notes: reply shape is table-oriented and entirely driven by `udp_tunnel_nic_info`. The static VXLAN case fabricates a one-entry table with type bitset `0`, so consumers need to interpret entry type, not only table types.
