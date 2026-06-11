# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/drop.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/drop.c`
- `Purpose:` TC drop parser.
- `Key symbols:` `tc_act_parse_drop()`, `mlx5e_tc_act_drop`.
- `Dependencies / integration:` Sets `MLX5_FLOW_CONTEXT_ACTION_DROP`.
- `Risks / study notes:` Marked terminating; any later actions are semantically irrelevant.
