# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/matcher.h`
- Purpose: declares matcher sizing constants, matcher state structs, and small helpers.
- Important symbols/config: assured collision sizing constants (`*_ASSURED_*`), `MLX5HWS_MATCHER_MAX_AT`, `struct mlx5hws_match_template`, `struct mlx5hws_matcher_match_ste`, and the main `struct mlx5hws_matcher` with flags, IP-version tracking, collision/resize pointers, and table-list linkage.
- Dependencies/integration: consumed by `matcher.c`, `rule.c`, and other internals; inline helpers surface matcher state such as jumbo, resizable, isolated, and insert-by-index mode.
- Risks/study notes: matcher tracks inferred outer/inner IP version state across rules, so rule admission checks in `rule.c` are stateful rather than purely local.
