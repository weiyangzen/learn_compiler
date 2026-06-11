# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.h

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.h`
- `Purpose:` Public interface for post-action tables.
- `Key symbols:` lifecycle helpers, FT getter, and handle-to-register writer.
- `Dependencies / integration:` Consumed by sample and meter code when building multi-stage TC pipelines.
- `Risks / study notes:` `mlx5e_tc_post_act_set_handle()` depends on mod-header action space being available in the target namespace.
