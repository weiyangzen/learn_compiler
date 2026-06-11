# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5dr.h

Source group: `group-002575-5401fc5176e1`
Grouped report: `Docs/researches/groups/group-002575-5401fc5176e1_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/mlx5dr.h`
- Purpose: public-ish internal API header for mlx5dr domain/table/matcher/rule/action lifecycle and buddy allocator support.
- Important symbols: opaque forward declarations; enums `mlx5dr_domain_type`, `mlx5dr_domain_sync_flags`, `mlx5dr_action_reformat_type`; `mlx5dr_match_parameters`; action-destination wrapper `mlx5dr_action_dest`; creation/destruction APIs for domains, tables, matchers, rules, and actions; `mlx5dr_is_supported()`; buddy allocator structs/APIs.
- Dependencies: used by `fs_dr.*` and other steering code as the external interface to the mlx5dr subsystem.
- Integration role: this header is the subsystem boundary. Callers outside `sws` mostly interact through these opaque APIs instead of `dr_types.h`.
- Risks: `mlx5dr_is_supported()` hard-codes support gating on RoCE and SW-owner capabilities, including a steering-format upper bound for `sw_owner_v2`; consumers must not bypass these checks.
- Study notes: compare this file with `dr_types.h`: `mlx5dr.h` is the narrow API surface, while `dr_types.h` exposes internal mechanics.
