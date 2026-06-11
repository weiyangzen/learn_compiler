# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/trap.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/trap.c`
- `Purpose:` Parser for trap-to-slow-path action.
- `Key symbols:` `tc_act_parse_trap()`, `mlx5e_tc_act_trap`.
- `Dependencies / integration:` Sets destination FT to `mlx5_eswitch_get_slow_fdb()`.
- `Risks / study notes:` Not marked terminating here, so overall parser behavior depends on higher-level flow rules.
