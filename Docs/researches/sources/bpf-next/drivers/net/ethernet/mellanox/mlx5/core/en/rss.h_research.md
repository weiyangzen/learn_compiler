# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rss.h`
- `Purpose:` Header for RSS context lifecycle and configuration APIs.
- `Key symbols:` `enum mlx5e_rss_init_type`, `struct mlx5e_rss_init_params`, `struct mlx5e_rss_params`, getters/setters for RXFH, hash fields, TIR lookup, and refcount helpers.
- `Dependencies / integration:` Bridges RX resources, channels, and flow-steering code to the underlying RSS implementation.
- `Risks / study notes:` API separates “init without TIRs” vs full TIR creation; lazy-TIR users must expect `mlx5e_rss_valid_tir()` to be false until first obtain/create.
