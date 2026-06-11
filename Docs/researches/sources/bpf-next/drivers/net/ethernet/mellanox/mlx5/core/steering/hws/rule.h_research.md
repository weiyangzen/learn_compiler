# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/rule.h`
- Purpose: declares rule state, saved match tags, resize bookkeeping, and helper APIs.
- Important symbols/config: tag sizes (`MLX5HWS_MATCH_TAG_SZ`, `MLX5HWS_JUMBO_TAG_SZ`), rule status/move enums, `struct mlx5hws_rule_match_tag`, `struct mlx5hws_rule_resize_info`, and `struct mlx5hws_rule` with live RTC IDs, action STE chunks, unioned tag/resize data, and `skip_delete`.
- Dependencies/integration: shared by `rule.c` and related send/resize paths; the saved control/data segments let resize re-emit an already prepared match STE against a destination matcher.
- Risks/study notes: the union between saved delete tag and resize pointer makes lifecycle ordering critical; `skip_delete` means some logical rule removals intentionally avoid deleting the underlying hardware entry because another complex-rule instance still shares the tag.
