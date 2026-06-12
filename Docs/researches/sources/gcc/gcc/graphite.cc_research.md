# Research: sources/gcc/gcc/graphite.cc

## Purpose
This file is the top-level Graphite pass driver. It prepares the function for polyhedral processing, discovers SCoPs, runs polyhedral construction and transformations, regenerates GIMPLE when profitable, repairs SSA/CFG state, and registers the Graphite passes with GCC's pass manager.

## Important APIs/Data Structures
- Main driver functions:
  - `graphite_transform_loops`
  - `graphite_transforms`
  - `gate_graphite_transforms`
- Shared SCEV cache:
  - `seir_cache_key`
  - `sese_scev_hash`
  - `cached_scalar_evolution_in_region`
- Canonicalization helpers:
  - `canonicalize_loop_closed_ssa`
  - `canonicalize_loop_form`
- Statistics/dump helpers:
  - `print_global_statistics`
  - `print_graphite_scop_statistics`
  - `print_graphite_statistics`
- Pass registrations:
  - `pass_graphite`
  - `pass_graphite_transforms`
- Global Graphite printer context: `isl_ctx *the_isl_ctx`.

## Control Flow
`gate_graphite_transforms` enables the pass whenever any Graphite-related optimization flag is active, forcing `flag_graphite` on if needed. `graphite_transforms` is the execute callback and skips functions with at most one loop.

`graphite_transform_loops` performs the real work. It rejects already parallelized functions, computes dominators, temporarily connects infinite loops to exit, creates the global ISL context, sorts sibling loops, and canonicalizes loop-closed SSA into the stricter form expected by Graphite code generation. It then creates the scalar-evolution cache, computes post-dominators, and calls `build_scops`.

For each discovered SCoP allowed by `dbg_cnt (graphite_scop)`, the driver attaches the shared ISL context, calls `build_poly_scop`, then `apply_poly_transforms`, and finally `graphite_regenerate_ast_isl`. Any successful regeneration marks the function as changed and emits an optimization remark.

After all SCoPs are processed, the driver destroys the SCEV cache and, if anything changed, performs deferred global repair: virtual operand renaming, SSA update, loop-closed SSA rewrite, loop structure verification, CFG cleanup, profile invalidation, recorded-exit release, and edge probability recomputation. It finally frees all SCoPs and the ISL context.

## Dependencies
- All Graphite subphases from `graphite.h`.
- GCC loop, CFG, dominance, SSA, scalar-evolution, profile, and dump infrastructure.
- `dbgcnt` gating and optinfo diagnostics.
- ISL availability; a non-ISL stub emits a `sorry` diagnostic instead of transforming.

## Integration Points
- This is the only file that ties SCoP detection, polyhedral lowering, scheduling, and AST-to-GIMPLE regeneration into a compiler pass pipeline.
- `cached_scalar_evolution_in_region` is used across multiple Graphite stages, so this file owns a cross-phase memoization service.
- Exposes `make_pass_graphite` and `make_pass_graphite_transforms` for GCC's pass manager.
- Sets the global `the_isl_ctx` used by `graphite-poly.cc` printers.

## Risks
- The pipeline spans CFG shape normalization, region discovery, schedule optimization, and SSA reconstruction; a bug in any phase can surface much later, making failures hard to localize.
- The pass deliberately delays SSA updates until all SCoPs are regenerated, which improves efficiency but increases coupling between intermediate phases.
- Profile information is invalidated rather than updated meaningfully after transformation, so downstream passes lose precision.
- Canonicalization rewrites exit-phi structure and edge order; if upstream loop invariants change, Graphite's assumptions can break before SCoP detection even starts.

## Test/Build Signals
- Has both `HAVE_isl` and no-ISL code paths, so build configuration changes behavior materially.
- Uses strong internal verification hooks: `checking_verify_loop_closed_ssa`, `checking_verify_ssa`, `checking_verify_loop_structure`.
- Emits detailed dump statistics and optimization remarks, indicating most practical validation is end-to-end Graphite testing rather than unit-level testing.
