# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/cmd.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/cmd.c`
Purpose: firmware command wrappers for scalable function lifecycle.

Important symbols/configuration: `mlx5_cmd_alloc_sf()/dealloc_sf()` issue `ALLOC_SF` and `DEALLOC_SF`; `mlx5_cmd_sf_enable_hca()/disable_hca()` toggle SF HCA state.

Dependencies/integration: used by SF hardware table and devlink SF management.

Risks: `mlx5_cmd_sf_disable_hca()` uses `MLX5_SET(enable_hca_in, in, embedded_cpu_function, 0)` instead of the matching `disable_hca_in` accessor; this may be harmless if field layouts are identical, but it is visibly inconsistent and worth checking against IFC definitions.

Study notes: intentionally minimal; higher-level state handling lives in SF table/devlink/vhca code.
