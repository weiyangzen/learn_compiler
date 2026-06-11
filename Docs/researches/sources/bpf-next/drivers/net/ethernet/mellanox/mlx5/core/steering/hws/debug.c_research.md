# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.c

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/debug.c`
- Purpose: debugfs dump generator that serializes context, send queues, STC resources, tables, matchers, match/action templates, definers, and action STE tables into a CSV-like stream.
- Output model: each record begins with a numeric `mlx5hws_debug_res_type`. Helpers like `hws_debug_dump_matcher()`, `hws_debug_dump_table()`, and `hws_debug_dump_context_send_engine()` write flat records suitable for post-processing.
- Key integrations: queries flow-table ICM addresses via `mlx5hws_cmd_flow_table_query()`, prints action types via `mlx5hws_action_type_to_str()`, and walks `ctx->tbl_list` plus `ctx->action_ste_pool`.
- Concurrency: whole dumps take `ctx->ctrl_lock`; action STE pool traversal additionally takes each pool mutex while iterating available tables.
- Risks: output stability depends on record formats and enum values staying aligned with whatever external tooling consumes them. Only `available` action STE tables are dumped, not `full` ones, so visibility is incomplete for saturated pools.
- Study notes: useful for understanding runtime object graphs without reading many internals. The CSV schema is implicit in the print order.
