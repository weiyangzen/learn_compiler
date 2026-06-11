# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lib/fs_chains.c`
- Purpose: creates and manages chained/prioritized flow-table graphs for tc/eswitch-style steering, including restore metadata on misses and automatic linkage across chain/prio/level tables.
- Key symbols: `struct mlx5_fs_chains` owns two rhashtables (`chains_ht`, `prios_ht`), default/end FTs, namespace parameters, and optional chain-ID mapping context; `mlx5_chains_create_table()` decides managed vs unmanaged table creation based on `IGNORE_FLOW_LEVEL` support; `create_chain_restore()` allocates chain mappings and miss `modify_hdr`/restore rules; `mlx5_chains_create_prio()` creates one table, reserved miss group, and miss rule to `next_ft`, then updates previous priority levels through `mlx5_chains_update_prio_prevs()`; public APIs are `mlx5_chains_get_table()/put_table()`, chain-range/prio-range helpers, global-table creation, and chain mapping add/remove.
- Dependencies/integration/risks: depends on fs core namespaces, mapping IDs, eswitch restore rules, modify-header support, and rhashtable lifetime rules. The miss-chain topology is subtle, especially with unmanaged tables and `FLOW_ACT_IGNORE_FLOW_LEVEL`; refcount mistakes would leak or prematurely tear down shared chain/prio objects.
