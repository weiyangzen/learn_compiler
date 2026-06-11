# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.c

Source group: `group-002570-1b4b4386c932`
Grouped report: `Docs/researches/groups/group-002570-1b4b4386c932_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/dev.c`
Purpose: discovers and materializes active SFs as Linux auxiliary devices, driven by VHCA state events and optional active-state scans.

Important symbols/configuration: `mlx5_sf_dev_table` holds xarray of live aux devices plus BAR addressing metadata; `mlx5_sf_dev_add()` instantiates `struct mlx5_sf_dev`, computes BAR window from `base_address + sf_index * sf_bar_length`, and registers the auxiliary device; notifier `mlx5_sf_dev_state_change_handler()` reacts to VHCA state transitions.

Dependencies/integration: uses VHCA event subsystem, auxiliary bus, PCI BAR 2 layout, SF capability sizing, and tracepoints from `diag/dev_tracepoint.h`.

Risks: there is acknowledged race between “active query says active” and remote inactivation; code accepts transient probe/remove churn; destruction relies on notifier quiescence plus workqueue shutdown to avoid device add/remove races.

Study notes: for externally generated SFs, `mlx5_sf_dev_create_active_works()` creates a dedicated workqueue to query all possible functions and enqueue probe work for already-active ones.
