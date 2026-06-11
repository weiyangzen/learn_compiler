# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.h`
- Purpose: lightweight bridge header holding DR-side wrappers embedded in flow-steering objects.
- Important symbols: `mlx5_fs_dr_action`, `mlx5_fs_dr_rule`, `mlx5_fs_dr_domain`, `mlx5_fs_dr_matcher`, `mlx5_fs_dr_table`; feature-gated declarations for `mlx5_fs_dr_is_supported()`, `mlx5_fs_dr_action_get_pkt_reformat_id()`, `mlx5_fs_cmd_get_dr_cmds()`.
- Dependencies: includes `mlx5dr.h`; compile-time behavior depends on `CONFIG_MLX5_SW_STEERING`.
- Integration role: provides the small attachment points used by generic flow-steering code to store mlx5dr objects inside broader FS objects.
- Risks: when software steering is disabled, stubbed inline functions return unsupported/null; callers must respect that configuration split.
- Study notes: the file is intentionally minimal; the most important detail is that `mlx5_fs_dr_rule` owns only the actions created by `fs_dr`.
