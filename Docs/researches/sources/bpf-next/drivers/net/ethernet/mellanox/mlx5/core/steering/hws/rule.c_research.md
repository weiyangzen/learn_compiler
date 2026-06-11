# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.c`
- Purpose: implements asynchronous rule create/update/destroy and resize-move paths by translating match parameters and rule actions into STE WQEs.
- Important symbols/config: `mlx5hws_rule_skip()` derives RX/TX insertion from rule or matcher flow source; `hws_rule_create_hws()` is the main write path that allocates action STEs, applies setters, builds tags, queues dependent WQEs, and saves delete/resize state; `hws_rule_check_*ip_version()` enforces rule/matcher consistency for ethertype versus IP-version matches.
- Dependencies/integration: depends on matcher state, definer tag creation, send-engine/WQE types, action-STE pools, and public rule APIs declared in `mlx5hws.h`. It is the place where matcher templates become actual RTC entries.
- Risks/study notes: `mlx5hws_rule_create()` bounds checks look off by one because `mt_idx == num_of_mt` and `at_idx == num_of_at` would pass the current `>=` test; action-STE allocation uses `!!ste_attr.rtc_0/1` before those fields are populated from the dependency WQE, which looks like a likely skip-RX/skip-TX propagation bug or at least wasted allocation.
