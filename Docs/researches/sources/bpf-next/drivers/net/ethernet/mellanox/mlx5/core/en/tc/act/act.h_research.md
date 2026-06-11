# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.h`
- `Purpose:` Shared TC action parser interface and parse-state definition.
- `Key symbols:` `struct mlx5e_tc_act_parse_state`, `struct mlx5e_tc_act`, optional hooks (`can_offload`, `parse_action`, `post_parse`, `offload_action`, `stats_action`, `get_branch_ctrl`, etc.).
- `Dependencies / integration:` Parse state carries cross-action context like encap/decap/MPLS flags, tunnel info, CT private state, ifindex list, and branch-control data for police.
- `Risks / study notes:` Several action parsers mutate shared booleans in `parse_state`; action ordering is semantically significant and bugs often come from unexpected parser interactions.
