# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/pedit.c`
- `Purpose:` Parses TC pedit/add actions into mlx5 modify-header action state.
- `Key symbols:` `pedit_header_offsets[]`, `set_pedit_val()`, `mlx5e_tc_act_pedit_parse_action()`, `tc_act_parse_pedit()`, `mlx5e_tc_act_pedit`.
- `Dependencies / integration:` Uses `parse_attr->hdrs` as a software accumulator; requires mod-header capability in the target namespace. For FDB flows, resets split bookkeeping after modification.
- `Risks / study notes:` Double-writing the same header word is rejected by overlapping mask detection. Legacy/unspecified pedit format is not supported.
