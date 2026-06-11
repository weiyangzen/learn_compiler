# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/vhca_tracepoint.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/vhca_tracepoint.h`
Purpose: tracepoint for incoming VHCA state events.

Important symbols/configuration: `mlx5_sf_vhca_event` logs device name, hardware function ID, software function ID (`sfnum`), and new VHCA state.

Dependencies/integration: emitted from `mlx5_vhca_event_notify()`.

Risks: none.

Study notes: this is the lowest-level visibility point before higher-level SF notifiers react.
