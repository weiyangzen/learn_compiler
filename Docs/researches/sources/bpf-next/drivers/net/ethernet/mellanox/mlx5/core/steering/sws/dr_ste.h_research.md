# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.h

Source group: `group-002574-c6570241bf17`
Grouped report: `Docs/researches/groups/group-002574-c6570241bf17_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/sws/dr_ste.h`
**Purpose.** Declares shared STE constants, helper macros, and the `mlx5dr_ste_ctx` vtable that hardware-specific implementations must populate.

**Important symbols/configuration.** Macros such as `DR_STE_SET_TAG`, `DR_STE_SET_ONES`, `DR_STE_SET_TCP_FLAGS`, `DR_STE_SET_MPLS`, and `DR_STE_SET_FLEX_PARSER_FIELD` encode the “consume and write” pattern used throughout builder code. `dr_ste_calc_flex_parser_offset()` maps flex parser IDs to 4-byte tag slots. `struct mlx5dr_ste_ctx` groups builder initializers, STE field getters/setters, action encoders, modify-header allocation hooks, and send-time formatting hooks. Version entry points `mlx5dr_ste_get_ctx_v0/v1/v2/v3()` expose per-format implementations.

**Dependencies.** Includes `dr_types.h`; nearly every steering source file depends on this header for shared contracts. Builder macros depend on `MLX5_SET`-style generated IFC layouts.

**Integration role.** This header defines the stable interface between core steering logic and per-hardware-format STE encoders.

**Risks.** The macros mutate source structs by zeroing consumed fields, so incorrect reuse of input objects can create hard-to-debug behavior. The vtable is broad; missing or inconsistent function population in a version-specific context will break matcher/rule generation indirectly.

**Study notes.** Treat this as the contract document for `dr_ste.c` and `dr_ste_v0.c`. Understanding `mlx5dr_ste_ctx` makes the rest of the subsystem much easier to follow.
