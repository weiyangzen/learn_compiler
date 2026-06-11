# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bridge.h`
- Simple feature-gated bridge-offload interface. With `CONFIG_MLX5_BRIDGE`, real init/cleanup are declared; otherwise callers get no-op inlines.
- Integration note: this keeps bridge support optional without cluttering call sites.
