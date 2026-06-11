# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.h`
- Purpose: shared state definitions for the filesystem-to-HWS adapter.
- Important symbols/config: `struct mlx5_fs_hws_actions_pool` holds shared actions and cached pool/xarray state; `struct mlx5_fs_hws_context`, `mlx5_fs_hws_table`, `mlx5_fs_hws_action`, `mlx5_fs_hws_rule`, and `mlx5_fs_hws_data` hold per-namespace, per-table, per-action, per-rule, and cached-action state; `mlx5_fs_hws_create_action_ctx` parameterizes lazy action creation.
- Dependencies/integration: included by `fs_hws.c` and `fs_hws_pools.c`; wraps public HWS objects (`mlx5hws_context`, `mlx5hws_table`, `mlx5hws_action`, `mlx5hws_bwc_*`) with mlx5 flow-steering ownership and caching semantics.
- Risks/study notes: `mlx5_fs_hws_action` mixes shared HWS action pointer, per-allocation pool data, and lazily materialized firmware reformat ID under a mutex; CONFIG-off stubs make the backend disappear cleanly, so call sites must tolerate `NULL`/`-EOPNOTSUPP`.
