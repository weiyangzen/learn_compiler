# Research: sources/gcc/gcc/omp-expand.h

## Purpose
`omp-expand.h` is a narrow interface header for GCC's OpenMP expansion stage. Its file comment states that this stage outlines certain OpenMP regions into helper functions, lowers other directives into explicit `libgomp` runtime calls, and manages the region graph used during expansion. The header itself deliberately exposes only the entry points needed by other middle-end code.

## Important APIs/data structures
- `struct omp_region`
  Forward declaration for the internal region tree/graph used by the OpenMP expansion logic. The full definition is intentionally hidden from header consumers, which keeps callers dependent only on the opaque handle.
- `void omp_expand_local (basic_block head)`
  Primary local-expansion entry point. The `basic_block` parameter indicates it operates from CFG/GIMPLE context rather than raw front-end trees.
- `void omp_free_regions (void)`
  Cleanup hook for releasing region state allocated by the OpenMP expander.
- `bool omp_make_gimple_edges (basic_block bb, struct omp_region **region, int *region_idx)`
  CFG/region-construction helper that links GIMPLE control-flow edges with OpenMP region bookkeeping and reports success/failure.

## Control flow
This header contains declarations only, so the control flow is implicit:
1. A caller discovers an OpenMP-containing basic block and invokes `omp_make_gimple_edges` to map CFG structure into `omp_region` state.
2. Expansion code later calls `omp_expand_local` to lower the local OpenMP region rooted at a given block.
3. After expansion is complete, `omp_free_regions` tears down the region data.

The structure of the API suggests a staged pipeline: build region edges first, perform expansion second, then reclaim region memory.

## Dependencies
- Depends on GCC CFG concepts through `basic_block`.
- Depends on the hidden `omp_region` representation defined elsewhere in the OpenMP expander implementation.
- Indirectly tied to GIMPLE and `libgomp`, per the file-level comment describing lowering responsibilities.

## Integration points
- Consumed by GCC middle-end passes that perform or coordinate OpenMP lowering.
- `omp_make_gimple_edges` sits at the boundary between generic CFG/GIMPLE handling and OpenMP-specific region modeling.
- `omp_expand_local` is the handoff from analysis/region construction into code generation for runtime calls and outlined helper functions.

## Risks
- The opaque `omp_region` type means callers must respect the creation/freeing protocol exactly; misuse would show up as leaks or stale region references rather than type errors.
- `omp_make_gimple_edges` mutates through pointer parameters, so incorrect caller setup for `region` or `region_idx` can corrupt expansion state.
- Because this is CFG-facing code, expansion ordering bugs can surface as malformed control flow rather than localized semantic errors.

## Test/build signals
- The header has a conventional include guard `GCC_OMP_EXPAND_H`, indicating it is intended for wide internal reuse.
- There are no inline helpers or templates here; build breakage from this file will usually come from declaration drift versus the implementation or from missing dependent GCC core types like `basic_block`.
- Relevant validation signals in the broader build would be successful OpenMP lowering tests and any CFG verification that runs after expansion.
