# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.c`
- Purpose: implements matcher lifecycle, resource sizing, template binding, RTC/STE allocation, table linkage, isolated-matcher handling, collision-table creation, action-template attachment, and resize prechecks.
- Important symbols/config: collision heuristics are driven by `hws_matcher_requires_col_tbl()` and `hws_matcher_rules_to_tbl_depth()`; `hws_matcher_bind_mt()` initializes definers and STE ranges; `hws_matcher_bind_at()` processes action templates and computes required action STE depth; `hws_matcher_connect*()` manages ordered matcher linkage inside a table.
- Dependencies/integration: tightly coupled to `definer.h`, `matcher.h`, table command helpers, pool/STC allocation, and action-template processing. It is the glue between public matcher API in `mlx5hws.h` and the low-level RTC/FT topology seen by `rule.c`.
- Risks/study notes: correctness depends on ordered rewiring of end flow tables and default-miss links under `ctx->ctrl_lock`; isolated matchers have separate connection rules from normal matchers; resize precheck compares definers and action-STE capacity, but not a deep equality of attached action templates.
