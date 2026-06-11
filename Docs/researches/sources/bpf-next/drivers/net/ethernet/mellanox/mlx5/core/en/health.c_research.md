# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.c

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/health.c`
- Purpose: mlx5e health utility layer for reporters, CQ/EQ diagnostics, SQ recovery, channel reopen recovery, and resource-dump export through devlink fmsg.
- Key symbols: reporter lifecycle `mlx5e_health_create_reporters/destroy_reporters`; diag emitters `mlx5e_health_cq_diag_fmsg`, `mlx5e_health_eq_diag_fmsg`; recovery helpers `mlx5e_health_sq_to_ready`, `mlx5e_health_recover_channels`, `mlx5e_health_channel_eq_recover`; dump helpers `mlx5e_health_rsc_fmsg_dump`, `mlx5e_health_queue_dump`.
- Dependencies/integration: ties Ethernet queue structures to core resource-dump support and devlink health reporters; takes locks (`rtnl`, `netdev_lock`, `state_lock`) before channel recovery.
- Risks/study notes: `mlx5_core_query_cq` return value is ignored in `mlx5e_health_cq_diag_fmsg`; binary dump emission chunks large resources into 1 KiB pieces for devlink; health reporting either uses devlink reporters or directly invokes recovery callbacks when reporters are absent.
