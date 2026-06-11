# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.h

Source group: `group-002554-8c881ae04514`
Grouped report: `Docs/researches/groups/group-002554-8c881ae04514_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/diag/en_tc_tracepoint.h`
- Purpose: tracepoints for TC flower configure/delete/stats and neighbor-used updates.
- Key symbols: event class `mlx5e_flower_template`, concrete events `mlx5e_configure_flower`, `mlx5e_delete_flower`, `mlx5e_stats_flower`, and `mlx5e_tc_update_neigh_used_value`.
- Dependencies/integration: depends on `net/flow_offload.h`, `en_rep.h`, and the helpers from `en_tc_tracepoint.c` via `__parse_action`.
- Risks/study notes: dynamic action ID arrays are copied from `f->rule`; null-rule cases are handled explicitly, printing `NULL` actions instead of dereferencing.
