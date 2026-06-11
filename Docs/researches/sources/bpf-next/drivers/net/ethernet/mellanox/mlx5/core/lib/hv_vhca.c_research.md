# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/hv_vhca.c`
- Purpose: Hyper-V VHCA coordination layer that multiplexes control/invalidate traffic to per-feature “agents” over config blocks.
- Key symbols: `struct mlx5_hv_vhca` owns a singlethread workqueue, agent array, and lock; `mlx5_hv_vhca_init()` registers block invalidation and creates the control agent; `mlx5_hv_vhca_invalidate()` queues invalidate work, which fans out to agents whose bit is set in the block mask; the control agent reads block 0, updates capabilities, dispatches `control` callbacks, and writes back command ack; `mlx5_hv_vhca_agent_create()/destroy()` manage agent slots and trigger control-block refresh; `mlx5_hv_vhca_agent_write()` chunks agent data into `mlx5_hv_vhca_data_block` records with sequence/offset metadata.
- Dependencies/integration/risks: depends on `hv.c` block I/O and one config-block namespace per agent type. The control protocol is simple but brittle: only one agent per type, block numbering is derived from type, and capability/command semantics are implicit in bitmasks.
