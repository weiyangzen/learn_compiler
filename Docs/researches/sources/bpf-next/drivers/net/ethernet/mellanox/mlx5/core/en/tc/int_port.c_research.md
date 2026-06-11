# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/int_port.c`
- `Purpose:` Internal-port offload registry for forwarding to/from OVS internal ports using metadata mappings and uplink RX restore rules.
- `Key symbols:` `struct mlx5e_tc_int_port`, `struct mlx5e_tc_int_port_priv`, `mlx5e_tc_int_port_get()/put()`, `mlx5e_tc_int_port_init_rep_rx()/cleanup_rep_rx()`, `mlx5e_tc_int_port_dev_fwd()`.
- `Dependencies / integration:` Requires eswitch metadata-match support plus `reg_c_preserve`; allocates metadata IDs via `mapping_ctx`, installs RX rules into uplink rep tables, and converts restore metadata back into a Linux netdev destination.
- `Risks / study notes:` `ul_rep_rx_ready` gates both allocation and lookup to avoid creating rules during uplink teardown. Cleanup only deletes RX rules and nulls pointers; the logical int-port objects remain until last ref is dropped.
