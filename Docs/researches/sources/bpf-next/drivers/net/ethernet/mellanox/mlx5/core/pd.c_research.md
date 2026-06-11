# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pd.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/pd.c`
Purpose: tiny wrapper around firmware commands to allocate/deallocate protection domains.

Important symbols/configuration: `mlx5_core_alloc_pd()` issues `MLX5_CMD_OP_ALLOC_PD` and returns `pdn`; `mlx5_core_dealloc_pd()` issues `MLX5_CMD_OP_DEALLOC_PD`.

Dependencies/integration: direct mlx5 command mailbox macros only.

Risks: no local lifetime tracking; callers must pair alloc/dealloc correctly.

Study notes: exported symbols suggest cross-subsystem use, likely by RDMA, flow steering, or memory registration paths.
