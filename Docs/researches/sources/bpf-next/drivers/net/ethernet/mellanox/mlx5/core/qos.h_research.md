# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/qos.h`
Purpose: QoS public declarations and debug logging wrappers.

Important symbols/configuration: `MLX5_DEBUG_QOS_MASK`, `qos_err/warn/dbg` macros, prototypes for QoS node create/update/destroy helpers.

Dependencies/integration: includes `mlx5_core.h`, exposing this API to the rest of mlx5 core.

Risks: none beyond API surface.

Study notes: header scope is intentionally small; scheduling command primitives live elsewhere.
