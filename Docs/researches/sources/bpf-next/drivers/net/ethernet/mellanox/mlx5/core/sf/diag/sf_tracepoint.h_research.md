# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/sf_tracepoint.h

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/diag/sf_tracepoint.h`
Purpose: tracepoints for SF allocation, activation, deactivation, free, and state updates.

Important symbols/configuration: standalone events cover add/free/hardware-allocation/deferred-free, plus an event class for activate/deactivate and a state-update event with explicit VHCA state.

Dependencies/integration: used by SF devlink and hardware-table code.

Risks: mostly observability-only.

Study notes: trace payloads consistently include port index, controller, and hardware function ID, making cross-file correlation easier.
