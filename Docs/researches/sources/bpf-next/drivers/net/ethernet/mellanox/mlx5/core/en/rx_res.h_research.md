# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rx_res.h`
- `Purpose:` Public RX resource API and feature bitmap definitions.
- `Key symbols:` `MLX5E_MAX_NUM_RSS`, `enum mlx5e_rx_res_features`, create/destroy/activate/configure/TIR getter functions.
- `Dependencies / integration:` Consumers include channel management, diagnostics, TLS offload, and RSS control paths.
- `Risks / study notes:` The header declares `bool mlx5_rx_res_rss_inner_ft_support(struct mlx5e_rx_res *res);` but no implementation is visible in this subset; worth checking elsewhere if tracing callers.
