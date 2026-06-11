# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.c`
- Purpose: implements bulk/pool sharing for HWS packet-reformat and modify-header actions, plus counter-to-HWS-action wrappers.
- Important symbols/config: `MLX5_FS_HWS_DEFAULT_BULK_LEN` is 65536 entries per bulk action; `mlx5_fs_hws_pr_pool_init()` and `mlx5_fs_hws_mh_pool_init()` attach generic `fs_pool` machinery to HWS-specific bulk creators/destructors; `mlx5_fc_get_hws_action()` and `mlx5_fc_put_hws_action()` wrap counter-backed cached actions.
- Dependencies/integration: depends on the generic `fs_pool` layer, the root FDB namespace being in HWS mode, and public HWS action constructors (`create_reformat`, `create_insert_header`, `create_modify_header`). Each bulk holds one shared HWS action and many per-entry offsets/data payloads.
- Risks/study notes: bulk destruction refuses to proceed if any entry is still acquired; modify-header pool matching is exact on encoded action words; bulk creation silently fails if the root FDB namespace is absent or not in HMFS mode, so callers rely on higher-layer context setup being correct.
