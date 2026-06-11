# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.c

Source group: `group-002568-4afa557527a2`
Grouped report: `Docs/researches/groups/group-002568-4afa557527a2_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/lag/port_sel.c`
- Purpose: builds and updates hardware port-selection flow steering for LAG hashing, using match definers plus TTC tables to map traffic classes/buckets to uplinks.
- Key symbols: `mlx5_lag_set_definer[_inner]()` chooses match-definer format IDs and mask fields by traffic type, tunnel status, and hash policy; `mlx5_lag_create_port_sel_table()` creates a `MLX5_FLOW_NAMESPACE_PORT_SEL` table and one hash-split flow group whose rules point each bucket to an uplink VHCA ID; `set_tt_map()` derives which `MLX5_TT_*` classes and tunnel handling are needed from `enum netdev_lag_hash`; `mlx5_lag_port_sel_create()` constructs definers then inner/outer TTCs; `mlx5_lag_port_sel_modify()` patches rule destinations when bucket-to-port mapping changes.
- Dependencies/integration/risks: tightly coupled to `lib/fs_ttc`, flow-definer formats (`22/23/29/30/31/32/0`), LAG bucket arrays, and device capabilities like `vhca_id`. Cleanup/rollback paths are explicit but complex; correctness depends on `ports[]` being 1-indexed device indices and on consistent `ldev->v2p_map` state during modification.
