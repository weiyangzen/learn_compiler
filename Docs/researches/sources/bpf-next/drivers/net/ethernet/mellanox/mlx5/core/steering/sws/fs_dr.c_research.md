# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.c

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/fs_dr.c`
- Purpose: bridges Linux flow steering (`fs_*`) to the mlx5dr software-steering backend.
- Important symbols: `mlx5_cmd_dr_create_flow_table()`, `mlx5_cmd_dr_destroy_flow_table()`, `mlx5_cmd_dr_create_flow_group()`, `mlx5_cmd_dr_create_fte()`, `mlx5_cmd_dr_update_fte()`, packet reformat / modify-header allocators, `mlx5_flow_cmds_dr`.
- Dependencies: uses both flow-steering core types (`mlx5_flow_table`, `fs_fte`, `mlx5_flow_rule`, namespace ops) and mlx5dr APIs (`mlx5dr_table_create`, `mlx5dr_matcher_create`, `mlx5dr_rule_create`, `mlx5dr_action_create_*`). Falls back to firmware commands for FW-owned terminal tables.
- Integration role: this is the main adaptation layer that translates FS actions and destinations into ordered `mlx5dr_action` arrays, manages temporary action ownership, and exposes the DR backend through `struct mlx5_flow_cmds`.
- Risks: action ordering is strict and encoded manually; multi-destination handling uses temporary `term_actions` plus a synthetic multi-dest table action; some combinations are explicitly unsupported; update path is create-new-then-delete-old, so partial failure handling matters; transient actions must be destroyed in reverse order to respect dependencies.
- Study notes: `mlx5_cmd_dr_create_fte()` is the critical function. It documents supported action ordering and shows exactly how kernel flow actions map into DR actions.
