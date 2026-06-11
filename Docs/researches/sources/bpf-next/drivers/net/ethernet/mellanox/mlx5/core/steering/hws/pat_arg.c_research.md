# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.c

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/pat_arg.c`
- Purpose: manages header-modify pattern caching, argument object sizing/allocation, inline GTA writes, reparse detection, and modify-action normalization.
- Important symbols/config: `mlx5hws_arg_*size*()` map byte/action counts to FW argument chunk sizes; `mlx5hws_pat_require_reparse()` flags modify patterns that can change parse structure; pattern cache APIs (`mlx5hws_pat_get_pattern`/`put_pattern`) memoize FW pattern IDs; `mlx5hws_pat_calc_nop()` inserts NOPs between dependent modify operations.
- Dependencies/integration: depends on PRM action encodings, send-engine WQE helpers, command-layer pattern/arg create/destroy APIs, and `ctx->pattern_cache`. It underpins modify-header and decap/insert/remove action programming.
- Risks/study notes: field-limitation checking is stubbed out to always succeed; cache lookup is a linear list under one mutex; `mlx5hws_pat_calc_nop()` can fail if dependency-induced NOP insertion exceeds `max_actions`, which matters for large modify-header programs.
