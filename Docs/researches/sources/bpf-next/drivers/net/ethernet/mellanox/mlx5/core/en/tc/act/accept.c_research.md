# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/accept.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/accept.c`
- `Purpose:` TC action parser for `FLOW_ACTION_ACCEPT`.
- `Key symbols:` `tc_act_parse_accept()`, `mlx5e_tc_act_accept`.
- `Dependencies / integration:` Sets `MLX5_FLOW_CONTEXT_ACTION_FWD_DEST` and an internal `MLX5_ATTR_FLAG_ACCEPT`; consumed through the generic action dispatch table.
- `Risks / study notes:` Accept is treated as terminating in the action descriptor; later parsing should stop here.
