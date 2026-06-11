# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sf.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/sf.h`
- Purpose: tiny helper header for subfunction capability queries.
- Key symbols: `mlx5_sf_start_function_id`, config-gated `mlx5_sf_supported`, `mlx5_sf_max_functions`.
- Dependencies/integration: wraps capability fields `sf_base_id`, `sf`, `max_num_sf`, `log_max_sf`.
- Risks: none beyond capability interpretation.
- Study notes: header-only capability helpers; behavior differs under `CONFIG_MLX5_SF`.
