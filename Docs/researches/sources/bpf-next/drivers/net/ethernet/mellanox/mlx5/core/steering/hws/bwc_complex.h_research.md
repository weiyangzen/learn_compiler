# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.h

Source group: `group-002571-e87d1257e303`
Grouped report: `Docs/researches/groups/group-002571-e87d1257e303_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/bwc_complex.h`
- Purpose: declarations for complex BWC matcher support.
- Important configuration: `MLX5HWS_BWC_COMPLEX_MAX_SUBMATCHERS` caps chained submatchers at 4.
- Key structs: `mlx5hws_bwc_complex_subrule_data` is the dedup/refcount record keyed by match tag; `mlx5hws_bwc_complex_submatcher` groups isolated table, jump action, matcher, tag hash, chain id allocator, and lock; `mlx5hws_bwc_matcher_complex_data` owns the submatcher array plus shared metadata/last actions.
- Integration role: this is the bridge between generic BWC matcher/rule code and the complex implementation file.
- Risks: the hard maximum of four submatchers is a functional limit; overlarge masks fail rather than degrade further.
- Study notes: use it as a field guide when navigating `bwc_complex.c`; the comments are concise and accurate.
