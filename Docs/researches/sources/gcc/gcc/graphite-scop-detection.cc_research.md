# Research: sources/gcc/gcc/graphite-scop-detection.cc

## Purpose
This file discovers Static Control Parts (SCoPs) in GIMPLE CFGs for Graphite. It identifies SESE loop regions that are structurally valid, affine enough for polyhedral modeling, rich enough to optimize, and safe with respect to control flow, scalar evolution, and memory-reference handling.

## Important APIs/Data Structures
- Public entry point: `build_scops (vec<scop_p> *)`.
- Visualization/debug helpers: `dot_all_sese`, `dot_sese`, `dot_cfg`, and the local `debug_printer`.
- `scop_detection`: main analysis class with methods for:
  - SESE discovery/merging: `get_sese`, `merge_sese`, `build_scop_depth`
  - legality filters: `harmful_loop_in_region`, `can_represent_loop`, `stmt_simple_for_scop_p`
  - region set maintenance: `add_scop`, `remove_subscops`, `remove_intersecting_scops`
  - affine checks: `graphite_can_represent_*`
- Data collection helpers:
  - `find_scop_parameters`
  - `try_generate_gimple_bb`
  - `build_alias_set`
  - `gather_bbs` dominator walker

## Control Flow
`build_scops` initializes debug output, asks `scop_detection::build_scop_depth` to walk loop nests outer-to-inner from the loop tree root, and collects lightweight `sese_l` candidates. `build_scop_depth` repeatedly forms SESE regions for child loops, tries to merge adjacent candidates at the same depth, and discards or finalizes candidates when legality checks fail.

Legality filtering is layered. `harmful_loop_in_region` traverses the region through dominator children, rejecting irreducible blocks, unstructured control flow, harmful statements, cold innermost loops, loops without data references, or loops whose trip counts/expressions cannot be represented affinely. `stmt_simple_for_scop_p` in turn rejects volatile side effects, unsupported calls/asm, non-integral conditions, data references with non-representable access functions, and unsupported GIMPLE forms.

Once lightweight SCoPs are selected, `build_scops` constructs full `scop` objects. A `gather_bbs` dominator walk records region basic blocks, active conditions/cases, loop-bound parameters, and interesting memory/scalar behavior. `try_generate_gimple_bb` gathers data references, cross-BB scalar reads/writes, PHI-related out-of-SSA approximations, and liveouts; only blocks with interesting state become `gimple_poly_bb`/`poly_bb` entries.

After basic-block gathering, `build_alias_set` builds an alias graph over `dr_info` records and uses SCC/component numbering as Graphite alias-set IDs. Remaining filters reject SCoPs with no loop-resident PBBs, too many data references, or too many parameters. Accepted SCoPs are pushed into the output vector for later polyhedral lowering.

## Dependencies
- GCC CFG, dominance, loop, and SESE utilities.
- Scalar evolution and iteration-count analysis (`number_of_latch_executions`, `number_of_iterations_exit`, `cached_scalar_evolution_in_region`).
- Data-reference analysis (`graphite_find_data_references_in_stmt`, `dr_may_alias_p`, `loop_nest_has_data_refs`).
- Graph and SCC utilities for alias-set construction.
- Graphite constructors from `graphite-poly.cc`.

## Integration Points
- Produces `scop` objects populated with region metadata, `pbbs`, collected `drs`, and parameter lists. These are the direct inputs to `build_poly_scop`.
- Uses `cached_scalar_evolution_in_region` from `graphite.cc`, so detection and later code generation share SCEV normalization behavior.
- Emits DOT-style region visualizations that help explain why specific regions were kept or rejected.
- Encodes out-of-SSA approximations for PHIs and cross-block scalars that later become scalar polyhedral references in `graphite-sese-to-poly.cc`.

## Risks
- Legality is conservative and spread across many filters; small changes in loop form, PHI shape, or SCEV precision can dramatically change SCoP coverage.
- Alias-set building rejects some may-alias cases unless they look shape-compatible enough to model by access functions alone; this trades coverage for safety.
- The modeling of PHIs and liveouts as scalar reads/writes is an approximation aimed at dependence preservation, so subtle SSA corner cases are sensitive here.
- Control-flow assumptions rely on well-formed dominance and post-dominance; fake exits and infinite loops require special handling and are easy failure points.

## Test/Build Signals
- Built only with `HAVE_isl`.
- Rich debug and dump strings for every rejection path suggest regression tests and manual dump inspection are central to validating coverage changes.
- No in-file selftests; robustness is exercised indirectly through Graphite enablement tests, legality diagnostics, and later SSA/CFG verification after transformation.
