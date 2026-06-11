# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/vport.c

Source group: `group-002576-e0bcd14e3b7a`
Grouped report: `Docs/researches/groups/group-002576-e0bcd14e3b7a_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/vport.c`
Purpose: mlx5 vport control/query layer for NIC/HCA firmware commands: state, MAC/MTU/VLAN/promisc, GUIDs, RoCE, counters, multiport affiliation, and “other function” caps. Important symbols: `mlx5_query_*` / `mlx5_modify_*`, `mlx5_roce_en_lock`, `mdev->roce.roce_en`, `MLX5_SET/GET/ADDR_OF`, capability gates like `MLX5_CAP_GEN(_2)` and `vport_group_manager`. Dependencies/integration: sits directly on mlx5 command mailboxes (`mlx5_cmd_exec*`), eswitch helpers, and exported symbols used by upper mlx5 subsystems. Risks/study notes: many operations depend on exact FW ABI fields and `other_vport` semantics; several APIs silently special-case vport 0 / ECPF / dual-port devices; RoCE enable is refcounted and serialized, so mismatched enable/disable calls or failed transitions are easy failure points.
