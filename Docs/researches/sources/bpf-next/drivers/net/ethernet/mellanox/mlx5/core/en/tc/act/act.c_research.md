# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/act/act.c`
- `Purpose:` Central action-dispatch table for TC offload parsing, with separate action maps for FDB and NIC namespaces.
- `Key symbols:` `tc_acts_fdb[]`, `tc_acts_nic[]`, `mlx5e_tc_act_get()`, `mlx5e_tc_act_init_parse_state()`, `mlx5e_tc_act_post_parse()`, `mlx5e_tc_act_set_next_post_act()`.
- `Dependencies / integration:` Every TC action parser hangs off these arrays; post-parse walks the same action list and calls optional callbacks. Post-action chaining relies on `post_act.c`.
- `Risks / study notes:` Namespace split is important: e.g. `FLOW_ACTION_REDIRECT` maps to `mirred` in FDB but `mirred_nic` in NIC mode. Missing table entries simply return `NULL`, so unsupported actions fail higher up.
