# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/fs_hws.c`
- Purpose: bridges legacy flow-steering commands to the HWS backend for FDB namespaces. It creates/destroys HWS namespaces, flow tables, flow groups, FTEs, shared actions, packet-reformat objects, and modify-header objects, and exposes them through `mlx5_flow_cmds_hws`.
- Important symbols/config: `MLX5HWS_CTX_MAX_NUM_OF_QUEUES`/`MLX5HWS_CTX_QUEUE_SIZE` size the HWS context; `mlx5_fs_init_hws_actions_pool()` builds shared tag/VLAN/drop/decap/remove-header actions plus reformat pools; `mlx5_fs_fte_get_hws_actions()` is the core translator from `fs_fte` actions/destinations into ordered `mlx5hws_rule_action[]`.
- Dependencies/integration: depends on `mlx5hws.h`, `fs_hws.h`, `fs_hws_pools.h`, `fs_core.h`, firmware fallback command ops, and xarray caching. It mixes native HWS tables/matchers/rules with firmware-managed terminal tables via `mlx5_fs_cmd_is_fw_term_table()`.
- Risks/study notes: action order is strict and hardware-defined; only VLAN-specific insert/remove-header cases are supported; `mlx5_cmd_hws_packet_reformat_dealloc()` appears to use the L2-to-L2 pool/type for `MLX5_REFORMAT_TYPE_L2_TO_L3_TUNNEL`, which looks inconsistent with allocation; pool creation via xarray is not obviously serialized, so concurrent first-use paths merit scrutiny.
