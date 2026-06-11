# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mpls.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/mpls.c`
- `Purpose:` MPLS push/pop action validation and parse-state mutation.
- `Key symbols:` `tc_act_can_offload_mpls_push()/pop()`, `copy_mpls_info()`, `tc_act_parse_mpls_push()/pop()`.
- `Dependencies / integration:` Push requires FDB `reformat_l2_to_l3_tunnel` capability and MPLS UC proto. Pop sets packet reformat and `L3_TO_L2_DECAP` flow flag for later VLAN-ETH push handling.
- `Risks / study notes:` Supported combinations are narrow: pop must be first or follow decap on bareudp; downstream mirred/VLAN logic consumes the parse-state flags.
