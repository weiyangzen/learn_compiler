# Research: sources/gcc/gcc/graphite-optimize-isl.cc

## Purpose
This file performs schedule optimization for a polyhedral SCoP using ISL. It computes dependence-constrained schedules, optionally tiles simple loop bands, and decides whether the resulting transformed schedule is worth keeping or whether Graphite should fall back to the original schedule.

## Important APIs/Data Structures
- `apply_poly_transforms (scop_p)`: public entry point used by the Graphite pass.
- `optimize_isl (scop_p)`: main optimizer when `flag_loop_nest_optimize` is enabled.
- `get_schedule_for_node_st`: bottom-up schedule-node rewrite that tiles simple permutable bands using `param_loop_block_tile_size`.
- `scop_get_domains`: converts all `scop->pbbs[i]->domain` sets into an `isl_union_set`.
- Relies on `scop->original_schedule`, `scop->transformed_schedule`, `scop->dependence`, and `scop->isl_context`.

## Control Flow
`apply_poly_transforms` chooses among three modes. If `flag_loop_nest_optimize` is set, it calls `optimize_isl`. Otherwise, if identity regeneration or full loop parallelization is requested, it copies `scop->original_schedule` into `scop->transformed_schedule`. If neither applies, it returns false and Graphite will skip code generation for that SCoP.

`optimize_isl` first adjusts ISL error and operation-budget settings from GCC params. It computes the SCoP domain, asks `scop_get_dependences` to populate `scop->dependence`, then gists those dependences against the domain to build validity and proximity constraints. It configures ISL schedule heuristics such as SCC serialization, band-depth maximization, coefficient bounds, and AST upper-bound shape.

ISL then computes a schedule from `isl_schedule_constraints`. The resulting schedule is post-processed bottom-up by `get_schedule_for_node_st`, which tiles leaf band nodes when the band is permutable, multidimensional, and tiling is enabled. Afterward the function restores ISL settings and checks for quota or generic errors.

Finally, it compares the original and transformed schedule maps. If they are identical, it logs that optimization was ineffective, prints the original schedule AST in dumps, replaces the transformed schedule with a copy of the original one, and returns whether identity/parallization modes still justify regeneration.

## Dependencies
- Heavy reliance on ISL scheduling APIs: `isl_schedule_constraints_*`, `isl_schedule_constraints_compute_schedule`, `isl_schedule_map_schedule_node_bottom_up`, band tiling, union-map/set gist operations.
- GCC tuning globals: `param_max_isl_operations`, `param_loop_block_tile_size`, `flag_loop_nest_optimize`, `flag_graphite_identity`, `flag_loop_parallelize_all`.
- Graphite helpers from `graphite.h`: `scop_get_dependences`, `print_schedule_ast`.
- GCC dump infrastructure for optimization notes and missed-optimization diagnostics.

## Integration Points
- Consumes polyhedral domains and dependence relations prepared by `graphite-sese-to-poly.cc` and dependence analysis elsewhere in Graphite.
- Produces `scop->transformed_schedule`, which is consumed directly by `graphite-isl-ast-to-gimple.cc` for AST generation and code regeneration.
- Schedule equality checks ensure downstream codegen only runs on genuinely transformed schedules unless explicitly asked to test identity regeneration.

## Risks
- Validity and proximity are currently the same relation, as noted by the in-file `FIXME`; that can limit schedule quality or misrepresent intended optimization objectives.
- Tiling is deliberately simple and only applies to leaf permutable bands, so many profitable schedules will not be tiled.
- ISL operation quotas can cause optimization to time out, yielding silent conservatism unless dumps are inspected.
- Identity-schedule fallback preserves correctness but can still trigger expensive regeneration if identity mode is enabled.

## Test/Build Signals
- Built only when `HAVE_isl` is true.
- Emits concrete optimization and timeout diagnostics through dump files, which is a strong sign this path is validated by GCC Graphite tests that inspect optimization remarks and generated code.
- No local selftests; correctness depends on downstream AST regeneration succeeding and on schedule equality/dependence behavior remaining stable.
