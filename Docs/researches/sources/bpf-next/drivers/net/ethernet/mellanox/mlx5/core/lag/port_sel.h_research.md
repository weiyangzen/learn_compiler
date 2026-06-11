# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.h`
- Purpose: data structures and API for LAG port-selection steering objects.
- Key symbols: `struct mlx5_lag_definer` bundles one match definer, flow table/group, and `rules[MLX5_MAX_PORTS * MLX5_LAG_MAX_HASH_BUCKETS]`; `struct mlx5_lag_ttc` holds a TTC plus per-traffic-type definers; `struct mlx5_lag_port_sel` tracks enabled traffic types and outer/inner TTC stacks.
- Dependencies/integration/risks: APIs are only active under `CONFIG_MLX5_ESWITCH`; callers depend on persistent sizing assumptions around `MLX5_MAX_PORTS` and `MLX5_LAG_MAX_HASH_BUCKETS`.
