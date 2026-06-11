# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/mp.c`
- Purpose: implements IPv4 FIB-driven LAG multipath offload state for `mlx5_lag`; it watches route/nexthop notifier events, tracks one selected multipath route in `ldev->lag_mp.fib`, and switches LAG mode/port affinity accordingly.
- Key symbols: `mlx5_lag_multipath_check_prereq()` gates support to ready 2-port devices with eswitch multipath prereqs; `mlx5_lag_set_port_affinity()` synthesizes a `lag_tracker`, emits `MLX5_DEV_EVENT_PORT_AFFINITY`, then calls `mlx5_modify_lag()`; `mlx5_lag_fib_route_event()` chooses between single-port affinity, normal affinity, or first-time `MLX5_LAG_MODE_MULTIPATH` activation; `mlx5_lag_fib_nexthop_event()` reacts to `FIB_EVENT_NH_ADD/DEL`; `mlx5_lag_fib_event()` copies notifier payloads into `mlx5_fib_event_work` and holds `fib_info` refs for deferred processing.
- Dependencies/integration/risks: depends on Linux FIB notifier API, RTNL locking, LAG core helpers, eswitch multipath capability checks, and the driver event chain. Workqueue deferral avoids doing heavy state changes in notifier context, but correctness depends on `mfi` staleness handling and on route-selection heuristics that only track one destination/prefix and reject duplicate nexthops on the same device.
