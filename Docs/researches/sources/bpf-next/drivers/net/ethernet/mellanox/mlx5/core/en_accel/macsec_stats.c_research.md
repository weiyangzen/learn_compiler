# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec_stats.c

Source group: `group-002559-6bc5f062f569`
Grouped report: `Docs/researches/groups/group-002559-6bc5f062f569_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec_stats.c`
- Purpose: ethtool stats-group adapter for MACsec hardware/flow-steering counters.
- Important symbols:
  - `mlx5e_macsec_hw_stats_desc[]`: maps `struct mlx5_macsec_stats` fields to ethtool strings.
  - `MLX5E_DECLARE_STATS_GRP_OP_*` implementations:
    - `num_stats`: returns MACsec counter count only if `priv->macsec` exists and the device supports MACsec.
    - `fill_strs`: exposes stat names.
    - `fill_stats`: refreshes MACsec FS stats and copies them to ethtool output.
- Dependencies:
  - mlx5e stats-group macros.
  - `priv->mdev->macsec_fs` accessors.
- Integration role: surfaces MACsec offload traffic/drop counters to userspace via standard ethtool stats plumbing.
- Risks:
  - `update_stats` is empty; this group relies on `fill_stats` doing the refresh, so callers must follow the normal stats collection sequence.
- Study notes:
  - This file is only presentation glue; real counter ownership lives in MACsec FS code.
