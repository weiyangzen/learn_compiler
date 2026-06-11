# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_fs_ethtool.c

Source group: `group-002560-5266118bf1ac`
Grouped report: `Docs/researches/groups/group-002560-5266118bf1ac_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en_fs_ethtool.c`
- Purpose: implements ethtool RX flow classification (`ETHTOOL_SRXCLSRL*`, `GRXCLSR*`) and RSS hash-field configuration on top of mlx5 flow tables in the ethtool namespace.
- Important symbols/configuration:
  - `struct mlx5e_ethtool_steering` owns per-priority L3/L4 and L2 flow tables plus an ordered rule list and total rule count.
  - `struct mlx5e_ethtool_rule` stores the original `ethtool_rx_flow_spec`, mlx5 flow handle, chosen table, and optional RSS object reference.
  - `get_flow_table()` selects/creates flow tables by flow type and tuple count; priorities encode specificity.
  - Parser/encoder helpers (`parse_tcp4`, `parse_udp6`, `parse_ether`, `set_flow_attrs`) translate ethtool match structs into `fte_match_param`.
  - Validation helpers reject unsupported masks and bound rule locations with `MAX_NUM_OF_ETHTOOL_RULES`.
- Dependencies visible here:
  - mlx5 flow namespace `MLX5_FLOW_NAMESPACE_ETHTOOL`.
  - Driver RX resources: direct TIR lookup, RSS context lookup/reference counting, RSS hash-field set/get.
  - Kernel ethtool flow-spec ABI, including `FLOW_EXT`, `FLOW_MAC_EXT`, `FLOW_RSS`, VLAN extension fields, and ring-cookie/drop semantics.
- Integration role:
  - Called from `en_ethtool.c` via `mlx5e_ethtool_get_rxnfc()`, `mlx5e_ethtool_set_rxnfc()`, `mlx5e_ethtool_get_rxfh_fields()`, and `mlx5e_ethtool_set_rxfh_fields()`.
  - Converts user-classifier rules into dedicated mlx5 flow tables and destinations, including RSS-context-targeted steering.
  - Maintains its own rule inventory independent of the main L2/VLAN/TTC tables in `en_fs.c`.
- Risks:
  - Flow validation is intentionally narrow; unsupported but plausible ethtool masks return errors, so ABI expectations must stay aligned with hardware capabilities.
  - Table lifetime is reference-counted by `num_rules`; incorrect increments/decrements would leak or prematurely destroy flow tables.
  - Rule replacement deletes an existing location before successfully installing the new rule, so failed replacement can remove the old classifier.
  - RSS-backed rules depend on stable RSS context existence and traffic-type mapping; unsupported flow-type/RSS combinations are rejected.
- Study notes:
  - `validate_flow()` explains the supported RXNFC subset better than the public API surface.
  - `flow_type_to_traffic_type()` is the bridge between ethtool flow families and mlx5 TTC/RSS traffic types.
  - The match compiler only programs outer headers; there is no visible support here for tunneled inner-header ethtool classifiers.
