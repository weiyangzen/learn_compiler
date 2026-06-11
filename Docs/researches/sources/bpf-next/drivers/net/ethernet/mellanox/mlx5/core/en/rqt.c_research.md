# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.c`
- `Purpose:` RQT (Receive Queue Table) creation, sizing, initialization, and redirection logic for direct and RSS/indirect receive steering.
- `Key symbols:` `mlx5e_rqt_init_direct()/indir()`, `mlx5e_rqt_redirect_direct()/indir()`, `mlx5e_rqt_size()`, `mlx5e_calc_indir_rqns()`, `mlx5e_rss_params_indir_init_uniform()`. Supports optional cross-vHCA RQ entries via `vhca_ids`.
- `Dependencies / integration:` Encodes HW command buffers with `MLX5_SET/ADDR_OF` and calls `mlx5_core_create/modify/destroy_rqt`. RSS hashing mode matters: XOR uses `mlx5e_bits_invert()` to permute indirection indices.
- `Risks / study notes:` `vhca_ids` require `cross_vhca_rqt` capability and range validation; failures return `-EOPNOTSUPP`/`-EINVAL`. Indirection tables are only checked against `num_rqns` at runtime, so bad ethtool input or driver bugs surface here.
