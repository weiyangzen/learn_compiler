# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge.c`
Purpose: core bridge-offload implementation for FDB learning/offload, per-bridge ingress/egress flow-table setup, VLAN push/pop actions, switchdev notifications, and bridge/vport lifecycle. Important symbols include `mlx5_esw_bridge_table_create()`, bridge/port/FDB/VLAN create-destroy helpers, `mlx5_esw_bridge_fdb_*` operations, VLAN protocol/filtering toggles, multicast enable hooks, and the rhashtable/xarray-backed metadata stores; dependencies span switchdev, netdevice, `bridge_priv.h`, `devcom`, counters, packet reformat, modify-header, and metadata matching. Integration role is the main switchdev bridge datapath for unicast bridging across eswitch vports; risks are high because flow-group indices are large and fixed, cleanup paths are deep, peer-eswitch paths depend on devcom ownership resolution, and VLAN-protocol changes flush state then recreate actions without transactional rollback.
