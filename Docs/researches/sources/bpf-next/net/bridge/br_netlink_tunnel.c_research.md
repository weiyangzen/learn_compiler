# Research: sources/bpf-next/net/bridge/br_netlink_tunnel.c

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_netlink_tunnel.c`
- Purpose: netlink encode/decode and update path for per-VLAN tunnel metadata on bridge ports, including compressed range representation for sequential VLAN/tunnel-ID mappings.
- Important symbols/config: `vlan_tunid_inrange()`, `br_get_vlan_tunnel_info_size()`, `br_fill_vlan_tunnel_info()`, `br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, and `vlan_tunnel_policy`. Range handling is driven by `BRIDGE_VLAN_INFO_RANGE_BEGIN/END`.
- Dependencies/integration/risk notes: called from `br_netlink.c` AF_SPEC processing and backed by `nbp_vlan_tunnel_info_add/delete()` plus `br_vlan_notify()`. The range contract is strict: end VID and tunnel ID must advance in lockstep, and notification coalescing in `__vlan_tunnel_handle_range()` makes correctness depend on both mutation result and current VLAN lookup state.
