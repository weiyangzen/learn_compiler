# Research: sources/gcc/gcc/sese.cc

## Purpose
This file implements helper operations for GCC single-entry single-exit (SESE) regions, mainly for Graphite and other CFG/SSA transformations. It computes region live-outs, inserts repair PHIs, reasons about loop nesting and scalar evolution inside a region, and can wrap a region in a synthetic conditional skeleton.

## Important APIs/data structures
- `new_sese_info` / `free_sese_info`: allocate and release `sese_info_t` bookkeeping.
- `sese_build_liveouts`: computes SSA names defined in the region and used outside it.
- `sese_insert_phis_for_liveouts`: creates exit PHIs for region live-outs after conditional movement.
- `move_sese_in_condition` and `set_ifsese_condition`: transform a region into the `else` branch of an `if (1)`-style shape and later replace the guard.
- `outermost_loop_in_sese`, `scalar_evolution_in_region`, `scev_analyzable_p`, `invariant_in_sese_p_rec`: analysis helpers over loops, SCEV, and invariance.
- `get_true_edge_from_guard_bb`, `get_false_edge_from_guard_bb`, `sese_trivially_empty_bb_p`, `print_edge`, `print_sese`.

## Control flow
- Live-out computation walks every basic block outside the region, scanning PHIs and statements for SSA uses whose definitions are inside the region, and records versions in bitmaps.
- Debug-only live-outs are postprocessed so debug binds referring to non-live exported SSA names get reset instead of receiving PHIs.
- Conditional movement splits the entry and exit edges, creates a new predicate block with a constant true condition, redirects the original region to the false branch, and records new `ifsese` subregions.
- Invariance and SCEV helpers recurse through SSA definitions, rejecting PHIs, calls, in-region VDEFs, and unsupported symbolic/loop-dependent forms.

## Dependencies
- Heavily tied to GCC middle-end IR: `tree`, `gimple`, SSA iterators, CFG utilities, loop analysis, scalar-evolution analysis, and dominance information.
- Uses memory-management helpers like `XNEW`, `XCNEW`, `BITMAP_ALLOC`, and `BITMAP_FREE`.
- Includes Graphite-relevant headers such as `tree-data-ref.h` and `tree-scalar-evolution.h`.

## Integration points
- Supplies common SESE operations to Graphite/polyhedral transforms and any pass that needs to isolate or move a CFG region while preserving SSA form.
- Works with dominance info, loop descriptors, and GIMPLE statement update APIs.
- The `ifsese` shape is an integration bridge between region movement and later code generation guarded by computed conditions.

## Risks
- Region reasoning depends on correct dominance and loop information; stale analysis data can silently invalidate membership checks.
- Live-out PHI insertion deliberately ignores virtual operands; passes relying on memory-state preservation must handle VOPs separately.
- The synthetic `if (1) ... else REGION` transformation mutates CFG shape significantly, so callers must maintain or recompute downstream analyses.
- Recursive invariance tests can be expensive or subtle around memory uses and debug statements.

## Test/build signals
- No embedded selftests in this file.
- Build-time signals come from its deep dependency on SSA, loop, and CFG infrastructure, implying it is used in optimized middle-end pipelines where those analyses are available.
