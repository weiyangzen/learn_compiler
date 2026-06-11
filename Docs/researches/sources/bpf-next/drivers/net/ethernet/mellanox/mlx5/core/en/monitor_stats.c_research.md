# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.c

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/monitor_stats.c`
- Programs firmware “monitor counters” and refreshes NDO stats when monitor events fire. It validates per-device capability, builds `set_monitor_counter` payloads for a fixed 802.3/Q-counter set, arms events, and registers an EQ notifier.
- Integration is with multi-device (`mlx5_sd_for_each_dev`) setups and the driver stats pipeline (`mlx5e_stats_update_ndo_stats`, `update_stats_work`). Risks: fixed counter-set assumptions are hardware-contract-sensitive, no error handling on command exec helpers here, and support requires all sibling devices to pass capability checks.
