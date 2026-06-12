# Research: sources/gcc/gcc/omp-simd-clone.cc

## Purpose
Implements GCC's IPA pass for OpenMP `declare simd` cloning. It decides whether a function can be cloned, parses SIMD-related clauses, creates clone symbols, rewrites signatures, and transforms clone bodies into lane-iterating loops that expose vectorization opportunities.

## Important APIs/data structures
- `expand_simd_clones(cgraph_node *)`: top-level per-function entry point.
- `simd_clone_clauses_extract`, `simd_clone_mangle`, `simd_clone_create`, `simd_clone_adjust`: main clone lifecycle helpers.
- `struct cgraph_simd_clone` and `cgraph_simd_clone_arg`: carry ABI, argument-kind, simdlen, mask, alignment, and vector type metadata.
- `ipa_param_body_adjustments`: remaps old scalar parameters to new vector/mask parameter layouts.
- `targetm.simd_clone.compute_vecsize_and_simdlen` and `targetm.simd_clone.adjust`: target hooks that select ABI shape and finalize the clone.

## Control flow
`expand_simd_clones` rejects inlined or `noclone` functions, optionally auto-adds `omp declare simd` for eligible OpenMP target functions, parses each attribute instance, asks the target hook for supported ISA/simdlen variants, mangles a `_ZGV...` ABI name, creates a clone node, then adjusts either just the declaration or the full body.

For definitions, `simd_clone_adjust` rewrites return and parameter types, materializes temporary SIMD arrays, rewrites uses via `ipa_simd_modify_function_body`, builds a scalar loop over `simdlen`, handles inbranch masks, emits PHIs for linear arguments, and updates SSA/dominance before returning.

## Dependencies
- GCC middle-end IR: `tree`, `gimple`, CFG, SSA, loops, EH cleanup.
- IPA/cgraph infrastructure for versioned clones.
- OpenMP front-end lowering metadata from `omp-low.h` and `omp-general.h`.
- Target hooks for vector ABI specifics.

## Integration points
Runs as `pass_omp_simd_clone`, a `SIMPLE_IPA_PASS` gated on `targetm.simd_clone.compute_vecsize_and_simdlen`. It feeds later vectorization by converting a cloned function body into a loop form with explicit SIMD lane state and target-specific calling convention.

## Risks
- Safety filtering for implicit clones is conservative; unsupported calls, EH, stores, volatile ops, and atomic-qualified types abort cloning.
- ABI correctness depends heavily on target hooks and mangling consistency.
- Body rewriting touches SSA, PHIs, abnormal edges, debug binds, and EH; regressions here can produce miscompiles or ICEs.
- Inbranch mask lowering has several mode-dependent paths and is easy to break for odd target mask encodings.

## Test/build signals
Built into the GCC IPA pipeline and compiled when OpenMP SIMD clone support is enabled by the target hook. Debug output uses `dump_file`/`TDF_DETAILS`. There are no local selftests in this file; practical validation comes from OpenMP/vectorizer tests and end-to-end compiler bootstrap coverage.
