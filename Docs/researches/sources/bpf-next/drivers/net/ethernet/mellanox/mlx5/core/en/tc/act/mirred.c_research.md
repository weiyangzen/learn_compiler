# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mirred.c`
- `Purpose:` FDB redirect/mirror parser for eswitch forwarding, including encap, VLAN devices, OVS internal ports, LAG/uplink handling, and multi-destination bookkeeping.
- `Key symbols:` `tc_act_can_offload_mirred()`, `parse_mirred_encap()`, `parse_mirred()`, `parse_mirred_ovs_master()`, `mlx5e_tc_act_mirred`, `mlx5e_tc_act_redirect`.
- `Dependencies / integration:` Talks to VLAN rewrite helpers, tunnel encap state, eswitch rep validation, internal-port forwarding, LAG helpers, and destination-array population in `esw_attr`.
- `Risks / study notes:` This is one of the densest action parsers: output-device duplication, MPLS prerequisites, same-switch validation, uplink special cases, and action ordering all interact. `redirect` is terminating while `mirred` is not, though both share parsing.
