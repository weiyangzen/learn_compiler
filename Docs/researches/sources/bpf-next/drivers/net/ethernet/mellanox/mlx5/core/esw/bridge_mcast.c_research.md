# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_mcast.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_mcast.c`
Purpose: multicast bridge offload support, covering MDB bookkeeping, per-port multicast flow tables/groups/handles, VLAN multicast actions, and global ingress snooping exceptions for IGMP/MLD. Key pieces are MDB rhashtable management, `mlx5_esw_bridge_port_mdb_attach/detach()`, `mlx5_esw_bridge_mcast_enable/disable()`, per-port mcast FT/FG/FH builders, and global ingress IGMP/MLD skip rules; dependencies are `devcom` for peer ownership, bridge private structs, tracepoints, metadata matching, and hardware ICMPv6 parse capability. Integration role is an optional bridge feature layered on top of the main bridge offload tables; risks include partial offload tolerated after MDB attach failures, dual global/per-port state coordination, and dependence on specific hardware capabilities (`fdb_multi_path_any_table`, `ignore_flow_level`, ICMPv6 flex parsing).
