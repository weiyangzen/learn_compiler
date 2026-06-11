# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/bridge_tracepoint.h

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/diag/bridge_tracepoint.h`
Purpose: tracepoint definitions for bridge FDB/VLAN/port/MDB events. Important symbols are the `DECLARE_EVENT_CLASS` templates and `DEFINE_EVENT` instances such as `mlx5_esw_bridge_fdb_entry_init/refresh/cleanup` and MDB attach/detach; dependencies are Linux tracepoint macros and `bridge_priv.h` structs. Integration role is lightweight runtime introspection; study note is that the FDB template reports age as `jiffies - lastuse`, so traces reflect software-maintained freshness rather than direct hardware counter timestamps.
