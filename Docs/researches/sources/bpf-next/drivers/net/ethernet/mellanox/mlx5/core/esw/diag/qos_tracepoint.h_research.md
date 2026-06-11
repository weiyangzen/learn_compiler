# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/qos_tracepoint.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/qos_tracepoint.h`
Purpose: tracepoint definitions for QoS scheduling lifecycle and configuration on vports and hierarchy nodes. Important symbols are `mlx5_esw_vport_qos_*`, `mlx5_esw_node_qos_*`, and helper field extraction via `mlx5_esw_qos_vport_get_sched_elem_ix()` / `..._get_parent()`; dependencies are tracepoints plus `eswitch.h` and `qos.h`. Integration role is observability for the complex QoS hierarchy; risk/study note is low, though emitted pointers (`parent`, `node`) are only useful when correlated with contemporaneous state.
