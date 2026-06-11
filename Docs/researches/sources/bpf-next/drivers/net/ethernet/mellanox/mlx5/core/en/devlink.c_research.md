# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/devlink.c`
- Purpose: creates nested devlink instances and devlink ports for mlx5e netdevices.
- Key symbols: `mlx5e_create_devlink`, `mlx5e_destroy_devlink`, `mlx5e_devlink_port_register`, `mlx5e_devlink_port_unregister`; static empty `mlx5e_devlink_ops`.
- Dependencies/integration: uses `devlink_alloc_ns`, nested-devlink linkage via `devl_nested_devlink_set`, and maps PF/uplink vs virtual functions to appropriate devlink port flavours and port indices.
- Risks/study notes: registration is unconditional once allocation succeeds; parent/switch ID is only set for PF eswitch managers using NIC system-image GUID.
