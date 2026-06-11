# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/neigh.h`
- Declares neighbor-tracking APIs for representor TC encap handling and feature-gates them behind `CONFIG_MLX5_CLS_ACT`.
- Study note: only init/cleanup get stubbed in the disabled case; the richer APIs are available only when TC offload support is compiled in.
