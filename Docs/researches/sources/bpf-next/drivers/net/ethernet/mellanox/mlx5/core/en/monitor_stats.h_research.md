# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.h`
- Minimal declaration header for monitor-counter support.
- No feature ifdefs here; callers must check `mlx5e_monitor_counter_supported()` before init/cleanup, matching the comments in the implementation.
