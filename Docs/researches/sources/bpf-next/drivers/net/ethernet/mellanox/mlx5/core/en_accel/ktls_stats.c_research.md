# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_stats.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_stats.c`
- Purpose: exports mlx5e kTLS software counters through ethtool stats.
- Important symbols: `mlx5e_ktls_sw_stats_desc`, `mlx5e_ktls_get_count()`, `mlx5e_ktls_get_strings()`, `mlx5e_ktls_get_stats()`.
- Dependencies: `priv->tls->sw_stats`, generic mlx5e stat formatting helpers, ethtool string helpers.
- Integration role: observability layer for kTLS context creation/deletion and pool activity.
- Risks/study notes: stats are SW-only and atomic64-backed; nothing here refreshes hardware state.
