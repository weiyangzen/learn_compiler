# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rqt.h`
- `Purpose:` Public RQT/RSS indirection API for the mlx5e RX stack.
- `Key symbols:` `struct mlx5e_rss_params_indir`, `struct mlx5e_rqt`, `MLX5E_INDIR_MIN_RQT_SIZE`, getters and init/redirect helpers.
- `Dependencies / integration:` Included by RSS and RX resource code; abstracts HW RQT object lifetime from higher-level RX steering code.
- `Risks / study notes:` `size` in `struct mlx5e_rqt` is used as an invariant during redirect; callers must keep `indir->max_table_size` aligned with the allocated RQT size.
