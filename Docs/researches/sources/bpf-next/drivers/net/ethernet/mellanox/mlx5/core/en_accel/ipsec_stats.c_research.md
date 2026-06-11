# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_stats.c

Source group: `group-002558-74d103c41b5c`
Grouped report: `Docs/researches/groups/group-002558-74d103c41b5c_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec_stats.c`
- Purpose: ethtool stats-group exposure for mlx5e IPsec hardware and software counters.
- Important symbols: static descriptor arrays for `mlx5e_ipsec_hw_stats` and `mlx5e_ipsec_sw_stats`; group ops `num_stats`, `fill_strs`, `fill_stats`; `MLX5E_DEFINE_STATS_GRP(...)`.
- Dependencies: `mlx5e_accel_ipsec_fs_read_stats()` for hardware counter refresh, atomic64-backed SW counters, and generic mlx5e ethtool stat macros.
- Integration role: user-visible observability for IPsec offload activity and failures.
- Risks/study notes: HW stats are read into `priv->ipsec->hw_stats` then emitted through the generic stat formatter; SW stats are atomic counters only.
