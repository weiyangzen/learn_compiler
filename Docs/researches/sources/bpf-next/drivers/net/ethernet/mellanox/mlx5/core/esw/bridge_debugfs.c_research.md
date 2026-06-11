# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_debugfs.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/bridge_debugfs.c`
Purpose: debugfs view over bridge FDB entries. Important symbols are seq-ops callbacks and `mlx5_esw_bridge_debugfs_init()/cleanup()` plus offloads-root init/cleanup; dependencies are `debugfs`, `seq_file`, `rtnl_lock`, bridge private structs, and cached flow-counter reads. Integration role is observability only; risk is low, with the main study point being that iteration runs under RTNL and reports cached rather than forced live counter values.
