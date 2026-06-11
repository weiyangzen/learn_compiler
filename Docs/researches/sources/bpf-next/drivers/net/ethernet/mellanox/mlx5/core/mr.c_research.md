# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mr.c

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/mr.c`
- Purpose: command wrappers for memory-region-related objects: mkeys, PSVs, and special terminate-scatter-list mkey query.
- Key symbols: `mlx5_core_create_mkey`, `mlx5_core_destroy_mkey`, `mlx5_core_query_mkey`, `mlx5_core_create_psv`, `mlx5_core_destroy_psv`, `mlx5_core_get_terminate_scatter_list_mkey`.
- Dependencies/integration: uses FW commands for mkeys/PSVs and helpers like `mlx5_idx_to_mkey`, `mlx5_mkey_to_idx`; exports symbols for RDMA consumers.
- Risks: `create_mkey` depends on caller-prepared input buffer contents, including low 8 bits of key; no extra sanity checks beyond FW return. `mlx5_core_get_terminate_scatter_list_mkey()` falls back silently to `MLX5_TERMINATE_SCATTER_LIST_LKEY` when unsupported or query fails.
- Study notes: this file is a pure command-marshaling layer; actual MR policy and lifetime live in higher RDMA code.
