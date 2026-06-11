# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.c

Source group: `group-002556-d00599bd53b3`
Grouped report: `Docs/researches/groups/group-002556-d00599bd53b3_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/tc/post_act.c`
- `Purpose:` Implements “post action” indirection: a separate flow table keyed by an allocated FTE ID register value, used to split original matching from later action execution.
- `Key symbols:` `struct mlx5e_post_act`, `struct mlx5e_post_act_handle`, `mlx5e_tc_post_act_init()/destroy()`, `mlx5e_tc_post_act_add()/del()`, `mlx5e_tc_post_act_offload()/unoffload()`, `mlx5e_tc_post_act_set_handle()`.
- `Dependencies / integration:` Requires global chain table support and flow-level ignore capability. Used by sample, meter branching, and action sequencing that needs an extra table hop.
- `Risks / study notes:` Post-action IDs come from an `xarray` limited by `MLX5_POST_ACTION_MASK`; exhaustion is possible. `post_attr` is normalized aggressively (`chain=0`, `prio=0`, `NO_IN_PORT`, no decap), so callers must not expect original placement semantics.
