# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mlx5.h

Source group: `group-002569-0b77d15b618b`
Grouped report: `Docs/researches/groups/group-002569-0b77d15b618b_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/mlx5.h`
- Purpose: small shared lib header for core helpers not belonging in the public driver header.
- Key symbols: reserved GID management prototypes, CR dump helpers, `mlx5_uplink_netdev_get/put`, `mlx5_get_sd`, `mlx5_set_sd`.
- Dependencies/integration: touches `mdev->mlx5e_res` and `dev->sd`; used by subsystems that need synchronized uplink netdev access or Socket-Direct state access.
- Risks: `mlx5_uplink_netdev_get()` unconditionally `netdev_hold(netdev, ...)`; callers rely on `uplink_netdev` being valid when invoked.
- Study notes: this is a glue header; actual behavior lives elsewhere.
