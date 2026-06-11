# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/rdma.h`
Purpose: small feature gate for the RoCE helpers.

Important symbols/configuration: when `CONFIG_MLX5_ESWITCH` is disabled, the API compiles to no-op inline stubs.

Dependencies/integration: used by callers that want unconditional buildability.

Risks: behavior differs entirely by Kconfig.

Study notes: typical mlx5 pattern for optional subsystem hooks.
