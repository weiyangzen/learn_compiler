# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ct.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/ct.c`
- `Purpose:` Connection-tracking TC action integration.
- `Key symbols:` `tc_act_can_offload_ct()`, `tc_act_parse_ct()`, `tc_act_post_parse_ct()`, `tc_act_is_multi_table_act_ct()`, `mlx5e_tc_act_ct`.
- `Dependencies / integration:` Delegates most semantics to `mlx5_tc_ct_parse_action()` and `mlx5_tc_ct_flow_offload()`. For eswitch flows, resets split bookkeeping to restart destination collection after CT.
- `Risks / study notes:` Commit as the final action is explicitly rejected. `CLEAR` is treated differently from normal CT for multi-table and “missable” behavior.
