# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mpesw.c`
- Purpose: implements LAG `MPESW` mode, where multiple ports participate through eswitch metadata and shared FDB handling rather than route affinity.
- Key symbols: `mlx5_mpesw_metadata_set()/cleanup()` allocate per-PF match metadata, program uplink ingress metadata, notify `MLX5_DEV_EVENT_MULTIPORT_ESW`, and free on rollback; `mlx5_lag_enable_mpesw()` validates mode/capability prereqs, removes devices, activates LAG in `MLX5_LAG_MODE_MPESW`, rescans drivers, reloads IB reps, and updates aggregate vport speed; `mlx5_lag_mpesw_queue_work()` wraps mode changes in workqueue/completion-based serialization; `mlx5_lag_mpesw_do_mirred()` rejects forwarding to a bond in MPESW mode.
- Dependencies/integration/risks: relies on eswitch offloads, `port_select_flow_table`, shared FDB support, devcom lock ordering, and driver rescan/reload flows. Failure handling is elaborate but fragile: device removal, LAG activation, IB rep reload, metadata programming, and driver rescans all have rollback edges.
