# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/adj_vport.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/adj_vport.c`
Purpose: manages “adjacent” delegated-VHCA vports by issuing firmware create/destroy/modify-vport-state commands and attaching them to eswitch bookkeeping. Key functions are `mlx5_esw_adj_vport_modify()`, `mlx5_esw_adjacent_vhcas_setup()/cleanup()`, and the create/destroy helpers that populate `vport->adjacent`, `vhca_id`, and `adj_info`; dependencies include firmware IFC command macros, eswitch vport alloc/free, ACL namespace add/remove, and rep add/remove. Integration role is dynamic expansion of the eswitch port set for delegated functions; risks are index management (`last_vport_idx--` assumes stack-like teardown), partial-creation rollback, and trust in queried delegated-VHCA records.
