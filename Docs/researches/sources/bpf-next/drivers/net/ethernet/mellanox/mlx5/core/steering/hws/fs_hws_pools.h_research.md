# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws_pools.h`
- Purpose: declares HWS packet-reformat/modify-header pool data structures and APIs.
- Important symbols/config: VLAN insert-header constants (`MLX5_FS_INSERT_HDR_VLAN_*`), decap header indices, `mlx5_fs_hws_pr`/`mlx5_fs_hws_pr_bulk`, and `mlx5_fs_hws_mh`/`mlx5_fs_hws_mh_bulk` capture per-entry offset/data attached to a shared HWS action.
- Dependencies/integration: shared by `fs_hws.c` and `fs_hws_pools.c`; integrates the generic `mlx5_fs_pool` allocator with HWS action objects and per-allocation payload copies.
- Risks/study notes: ownership is split: the pool owns the shared HWS action, while callers own the copied `data` buffer in each acquired entry and must free it before release.
