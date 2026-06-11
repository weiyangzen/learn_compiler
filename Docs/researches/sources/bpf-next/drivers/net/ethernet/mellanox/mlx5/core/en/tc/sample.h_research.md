# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/sample.h`
- `Purpose:` Sample-offload API and per-flow sample attribute definition.
- `Key symbols:` `struct mlx5e_sample_attr`, sample offload/init helpers, build-time stubs under `CONFIG_MLX5_TC_SAMPLE`.
- `Dependencies / integration:` Parsed sample actions fill this struct before `tc/sample.c` consumes it.
- `Risks / study notes:` `sample_flow` is an internal backpointer stored in the public attr struct; lifetime is tied to rule offload/unoffload.
