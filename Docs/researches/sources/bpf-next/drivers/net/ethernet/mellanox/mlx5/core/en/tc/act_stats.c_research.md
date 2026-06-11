# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act_stats.c`
- `Purpose:` Tracks per-TC-action software-visible stats by mapping TC action cookies to mlx5 flow counters.
- `Key symbols:` `struct mlx5e_tc_act_stats_handle`, `struct mlx5e_tc_act_stats`, `mlx5e_tc_act_stats_add_flow()/del_flow()/fill_stats()`.
- `Dependencies / integration:` Uses `rhashtable`, RCU, and cached `mlx5_fc` counters. Flows opt in via `USE_ACT_STATS` and carry `tc_act_cookies`.
- `Risks / study notes:` Duplicate cookies within a flow are deduplicated only by checking against `last_cookie`, which assumes adjacent identical IDs. Deletion is lock-protected, but stat reads update `lastbytes/lastpackets` under RCU without extra locking.
