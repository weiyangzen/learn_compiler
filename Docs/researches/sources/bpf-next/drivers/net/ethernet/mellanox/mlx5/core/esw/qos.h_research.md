# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.h

Source group: `group-002565-1143ebbc748f`
Grouped report: `Docs/researches/groups/group-002565-1143ebbc748f_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/qos.h`
- **Purpose:** Public QoS interface for the mlx5 e-switch layer; this header only exposes entry points and keeps all behavior behind `CONFIG_MLX5_ESWITCH`.
- **Important symbols/configuration:** `mlx5_esw_qos_init()` / `mlx5_esw_qos_cleanup()` manage global QoS state; `mlx5_esw_qos_set_vport_rate()` / `mlx5_esw_qos_get_vport_rate()` / `mlx5_esw_qos_vport_disable()` manage per-vport bandwidth; `mlx5_esw_qos_vport_qos_free()`, `mlx5_esw_qos_vport_get_sched_elem_ix()`, and `mlx5_esw_qos_vport_get_parent()` expose scheduler-node state; the `mlx5_esw_devlink_rate_*` functions are the devlink rate callback surface for leaf/node tx share, tx max, TC bandwidth, parent changes, and node create/delete.
- **Dependencies:** Uses mlx5 e-switch/vport types plus `struct devlink_rate` and `struct netlink_ext_ack`; concrete scheduler types are only referenced by pointer.
- **Integration role:** This is the contract between core e-switch lifecycle code, per-vport management, and devlink rate/QoS control paths.
- **Risks:** No stub declarations here for `!CONFIG_MLX5_ESWITCH`, so callers must include this only where build guards are already correct; semantics of rate units and scheduler ownership are not documented in this header.
- **Study notes:** Read this together with `struct mlx5_vport.qos` and `struct mlx5_eswitch.qos` in `eswitch.h`; the devlink callbacks imply QoS is exposed as a tree of rate nodes plus per-vport leaves.
