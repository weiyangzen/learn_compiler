# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/vhca_event.c`
Purpose: VHCA state event subsystem. It arms firmware for per-function state changes, converts EQ notifications into queried state snapshots, traces them, and fans them out over a blocking notifier chain.

Important symbols/configuration: `mlx5_vhca_event_init()` allocates `MLX5_DEV_MAX_WQS` singlethread workqueues; `mlx5_vhca_state_change_notifier()` turns each EQE into queued work keyed by `function_id % MLX5_DEV_MAX_WQS`; `mlx5_vhca_event_notify()` re-queries state, rearms events, emits tracepoint, and calls notifier chain listeners.

Dependencies/integration: uses EQ notifier registration, VHCA IFC definitions, command mailbox wrappers, and consumer notifiers from SF device discovery, SF devlink state, and SF hardware table cleanup.

Risks: event delivery is async and re-query based, so state is “current when worker runs”, not necessarily exactly what the EQE first reported; failure to query silently drops notification; cleanup must stop EQ notifiers and flush all workqueues.

Study notes: `mlx5_vhca_state_cap_handle()` is the capability-programming hook that asks firmware to generate all relevant VHCA state events during device setup.
