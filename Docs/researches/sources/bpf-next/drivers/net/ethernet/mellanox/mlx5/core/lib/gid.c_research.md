# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/gid.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/gid.c`
- Purpose: reserves and allocates a subset of RoCE GID table entries for internal driver use, and programs individual RoCE address slots.
- Key symbols: `mlx5_init_reserved_gids()` seeds `ida` state from `roce_address_table_size`; `mlx5_core_reserve_gids()` shifts the reserve window downward while enforcing `MLX5_MAX_RESERVED_GIDS`; `mlx5_core_reserved_gid_alloc()/free()` allocate/free indices within the reserved range; `mlx5_core_roce_gid_set()` fills `set_roce_address_in` with MAC/GID/VLAN/version/L3-type and optional `vhca_port_num`.
- Dependencies/integration/risks: depends on RoCE and Ethernet port capabilities, `ida`, and the `SET_ROCE_ADDRESS` command. Reservation is global mutable state in `dev->roce.reserved_gids`, so mismatched reserve/unreserve or alloc/free would corrupt the reserved window.
