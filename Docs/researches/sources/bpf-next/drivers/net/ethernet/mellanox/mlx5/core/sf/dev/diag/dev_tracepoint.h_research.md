# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/diag/dev_tracepoint.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/diag/dev_tracepoint.h`
Purpose: tracepoint definitions for SF auxiliary device add/remove lifecycle.

Important symbols/configuration: event class `mlx5_sf_dev_template` captures parent device name, `mlx5_sf_dev *`, aux ID, hardware function ID, and user-visible `sfnum`; concrete events are `mlx5_sf_dev_add` and `mlx5_sf_dev_del`.

Dependencies/integration: included with `CREATE_TRACE_POINTS` in `sf/dev/dev.c`.

Risks: tracepoints expose raw pointer values (`sfdev=%p`) for correlation.

Study notes: useful for reconstructing probe/remove ordering across asynchronous VHCA events.
