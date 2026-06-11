# Research: sources/bpf-next/drivers/vdpa/mlx5/net/debug.c

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/mlx5/net/debug.c`
Optional debugfs instrumentation for mlx5 vDPA net: exposes TIR number, RX flow-table ID, and optionally per-rule packet/byte counters when `CONFIG_MLX5_VDPA_STEERING_DEBUG` is enabled. Integration is purely diagnostic through `mlx5_vdpa_add_*`/`remove_*` hooks called from the main net driver. Risk is limited to observability complexity: debugfs is non-stable, conditional, and some creation failures silently degrade visibility rather than functionality.
