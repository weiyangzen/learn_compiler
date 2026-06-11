# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.c

Source group: `group-002564-2e47ac4f498d`
Grouped report: `Docs/researches/groups/group-002564-2e47ac4f498d_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/esw/ipsec_fs.c`
Purpose: adapts generic mlx5 IPsec flow-steering to eswitch/FDB namespaces. Important symbols are RX/TX create-attr setters, RX metadata-reg-C1 object-ID mapping (`mlx5_esw_ipsec_rx_setup_modify_header()`, `..._rule_add_match_obj()`, `..._ipsec_obj_id_search()`), pass-destination lookup into chains table `(0,1,0)`, and `mlx5_esw_ipsec_restore_dest_uplink()` which rewrites existing TC flow destinations when needed; dependencies include eswitch chains, IPsec SA structures, xarray mapping, and optionally TC flow tables when `CONFIG_MLX5_CLS_ACT` is enabled. Integration role is the steering glue between IPsec acceleration and eswitch datapaths; risks are metadata-bit overloading (`reg_c_1` tunnel bits reused for IPsec) and asynchronous restoration over all reps/TC flows.
