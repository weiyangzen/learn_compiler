# Research: sources/gcc/gcc/dominance.h

## Purpose
`dominance.h` declares GCC's public dominator/post-dominator analysis interface. It exposes computation, teardown, query, incremental-update, and availability-state APIs used throughout CFG-based optimization passes.

## Important APIs/Data Structures
- Direction enums: `cdi_direction` with `CDI_DOMINATORS` and `CDI_POST_DOMINATORS`.
- Availability enum: `dom_state` with `DOM_NONE`, `DOM_NO_FAST_QUERY`, and `DOM_OK`.
- Computation APIs: `calculate_dominance_info`, `calculate_dominance_info_for_region`.
- Destruction APIs: `free_dominance_info`, `free_dominance_info_for_region`.
- Query/update APIs: `get_immediate_dominator`, `set_immediate_dominator`, `get_dominated_by`, `get_dominated_by_region`, `get_dominated_to_depth`, `get_all_dominated_blocks`, `redirect_immediate_dominators`, `nearest_common_dominator`, `nearest_common_dominator_for_set`, `dominated_by_p`, `bb_dom_dfs_in`, and `bb_dom_dfs_out`.
- Maintenance APIs: `recompute_dominator`, `iterate_fix_dominators`, `add_to_dominance_info`, `delete_from_dominance_info`, `first_dom_son`, and `next_dom_son`.
- State helpers: `dom_info_state`, `set_dom_info_availability`, `dom_info_available_p`, `verify_dominators`, and `checking_verify_dominators`.

## Control Flow
- The header is declarative, but it establishes the standard lifecycle: compute dominance info, query or update it through passes, optionally verify it in checking builds, and free it when invalidated or no longer needed.
- `checking_verify_dominators` is the only inline behavior; it conditionally runs the expensive verifier when `flag_checking` is enabled.

## Dependencies
- Depends on GCC CFG concepts such as `basic_block`, `function`, `bitmap`, and `vec<basic_block>`.
- Exposes `auto_vec<basic_block>` in return types, so callers must participate in GCC's vector conventions.

## Integration Points
- This is the canonical include for any pass that needs dominator or post-dominator services.
- The dual overloads taking `function *` versus using `cfun` let both local and more explicit callers share the same subsystem.
- Region-oriented APIs support transformations that reason about reducible subsets rather than whole functions.

## Risks
- The public surface is broad; callers can both compute and mutate dominance state, which increases the chance of inconsistent partial updates if lifecycle rules are ignored.
- `DOM_NO_FAST_QUERY` versus `DOM_OK` matters for performance-sensitive queries; passes that mutate the tree without restoring fast-query data may silently degrade analysis performance.

## Test/Build Signals
- No tests are embedded here.
- The header's numerous declarations form a compile-time contract for many optimization passes; API drift produces wide build fallout.
- `checking_verify_dominators` is an explicit hook encouraging runtime validation in checking builds.
