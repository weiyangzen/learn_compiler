# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.h

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.h`
- Purpose: public interface for chained flow-table management.
- Key symbols: `enum mlx5_chains_flags`, `struct mlx5_chains_attr`, and APIs for capability queries, table get/put, end/global table access, chain mapping, create/destroy, and end-FT replacement.
- Dependencies/integration/risks: feature exists only with `CONFIG_MLX5_CLS_ACT`; otherwise most entry points are stubbed to `ERR_PTR(-EOPNOTSUPP)` or no-ops, so callers must branch on availability.
