# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/police.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/police.c`
- `Purpose:` TC police/meter offload parser plus action-object lifecycle hooks.
- `Key symbols:` `police_act_validate()`, `fill_meter_params_from_act()`, `tc_act_parse_police()`, `tc_act_police_offload()/destroy()/stats()`, `tc_act_police_get_branch_ctrl()`.
- `Dependencies / integration:` Consumes flow-meter infrastructure (`meter.c`) and exposes branch-control semantics for conform/exceed paths. MTU policing uses match-ranges; rate policing uses ASO execution.
- `Risks / study notes:` Unsupported fields (`peakrate`, `avrate`, `overhead`) are hard rejected. Destroy path intentionally drops two references to the meter handle: one for lookup, one for persistent ownership.
