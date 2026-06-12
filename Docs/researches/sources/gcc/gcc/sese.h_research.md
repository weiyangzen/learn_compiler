# Research: sources/gcc/gcc/sese.h

## Purpose
This header defines GCC's public interface for single-entry single-exit regions. It packages region boundaries, Graphite-specific metadata, region-membership predicates, loop-depth helpers, and declarations for analysis/transformation routines implemented in `sese.cc`.

## Important APIs/data structures
- `sese_l`: lightweight region descriptor holding `entry` and `exit` edges with a truthy conversion operator.
- `sese_info_t` / `sese_info_p`: richer region state containing `liveout`, `debug_liveout`, `params`, `rename_map`, `bbs`, and optional `if_region`.
- Membership helpers: `get_entry_bb`, `get_exit_bb`, `bb_in_region`, `bb_in_sese_p`, `stmt_in_sese_p`, `defined_in_sese_p`, `loop_in_sese_p`.
- Loop utilities: `sese_loop_depth`, `outermost_loop_in_sese`.
- Analysis/transformation declarations: `new_sese_info`, `free_sese_info`, `sese_insert_phis_for_liveouts`, `scalar_evolution_in_region`, `scev_analyzable_p`, `invariant_in_sese_p_rec`, `sese_build_liveouts`, `sese_trivially_empty_bb_p`.
- Conditional-region structures: `ifsese_s`, `move_sese_in_condition`, `set_ifsese_condition`, `if_region_entry`, `if_region_exit`, `if_region_get_condition_block`.
- Graphite helper types: `scalar_use` and `gimple_poly_bb` with conditions, data references, and scalar read/write reference vectors.

## Control flow
- Inline predicates use dominance and loop ancestry to decide whether blocks, statements, SSA names, or loops belong to a region.
- `sese_loop_depth` walks outward through loop parents until the region boundary is crossed.
- `gbb_loop_at_index` and `nb_common_loops` map polyhedral basic-block metadata back to GIMPLE loop nesting within a region.

## Dependencies
- Depends on GCC CFG, loop, GIMPLE, tree, bitmap, and hash-map types being available at inclusion sites.
- Region-membership predicates call `dominated_by_p`, so dominance info must exist when used.
- Graphite-oriented comments and structures imply tight coupling to polyhedral analysis code.

## Integration points
- Shared contract between SESE analysis/transformation code and Graphite consumers.
- `rename_map`, parameter vectors, and `gimple_poly_bb` fields show direct use in region outlining, SCoP construction, and dependence modeling.
- Debug/liveout fields align with later SSA repair and debug-info preservation steps.

## Risks
- Many helpers are inline and assume valid CFG edges, dominance data, and loop descriptors; misuse can trigger assertions or misclassification.
- `vec_find` is linear and suitable only for small vectors or infrequent lookups.
- Region semantics hinge on edge boundaries rather than just block sets, which can be easy for callers to misunderstand.

## Test/build signals
- Header-only predicates and declarations expose infrastructure rather than tests.
- The Graphite comments and data members are the main build signal that this header participates in polyhedral middle-end functionality.
