# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/fs.h`
- Purpose: main interface for mlx5e NIC flow steering and related tables.
- Key symbols: flow-table priority/level enums; structs `mlx5e_flow_table`, `mlx5e_l2_rule`, `mlx5e_promisc_table`, `mlx5e_l2_table`; APIs for TTC, VLAN/L2 mode programming, namespace getters/setters, ARFS/ethtool/PTP/UDP/ANY table accessors, trap helpers.
- Dependencies/integration: sits between netdevice logic and mlx5 flow-steering core; heavily conditioned by features like ARFS, TLS, IPsec/PSP, RXNFC.
- Risks/study notes: many features are optional stubs under config guards; several accessor/setter pairs imply opaque `mlx5e_flow_steering` internals live elsewhere, so this header is primarily a control-plane contract.
