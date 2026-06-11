# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_priv.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_priv.h`
Purpose: private bridge data model and all table sizing/index constants. Important content is the dense set of `MLX5_ESW_BRIDGE_*` size/index macros with `static_assert`s, bridge/FDB/MDB/VLAN/port struct layouts, bridge flags, and private helper prototypes; integration role is the ABI between `bridge.c`, multicast/debugfs/trace code, and any future bridge helpers. Main study note is that the table layouts are hardware-programming critical: flow-group ranges must stay synchronized with creator functions and total sizes are asserted against power-of-two table limits.
