# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/devcom.c`
- Purpose: generic inter-device component registry for mlx5 peer coordination, with match attributes, shared readiness state, peer iteration, and broadcast events with rollback.
- Key symbols: global lists `devcom_dev_list` and `devcom_comp_list`; `mlx5_devcom_register_device()` wraps a `mlx5_core_dev` in refcounted `mlx5_devcom_dev`; `mlx5_devcom_register_component()` finds or creates a refcounted `mlx5_devcom_comp` keyed by component ID + match attr + optional namespace; `mlx5_devcom_send_event()` calls the registered handler on peers and rolls back prior peers on failure; peer iteration uses `mlx5_devcom_for_each_peer_begin/end()` plus `mlx5_devcom_get_next_peer_data[_rcu]()`.
- Dependencies/integration/risks: used by shared clock, MPV/IPsec, and other multi-function coordination. Concurrency is nontrivial: global mutexes protect registries, each component has an RW semaphore and RCU data pointer, and `ready` must be set under the component lock for iteration to proceed safely.
