# Research: sources/gcc/gcc/omp-simd-clone.h

## Purpose
Provides the public declaration for the OpenMP SIMD clone expansion entry point used by the GCC middle end.

## Important APIs/data structures
- `expand_simd_clones(struct cgraph_node *)`: exported function that analyzes one cgraph node and creates any required SIMD clones.

## Control flow
This header has no logic. Its role is to let other GCC compilation units call the clone expander without depending on the full implementation file.

## Dependencies
- Depends on `struct cgraph_node` being visible at include sites.
- Protected by `GCC_OMP_SIMD_CLONE_H`.

## Integration points
Acts as the narrow interface between the pass registration / IPA traversal code and the implementation in `omp-simd-clone.cc`. Keeping the API to a single function suggests the implementation intentionally hides all clone metadata and rewriting helpers inside the `.cc` file.

## Risks
- Minimal surface area means low maintenance burden, but callers must already satisfy the cgraph/body invariants expected by `expand_simd_clones`.
- Because only the entry point is exposed, any future need for finer-grained reuse would require API expansion.

## Test/build signals
Its correctness signal is compile-time only: if include dependencies or the function signature drift from the implementation, GCC fails to compile. Runtime behavior is exercised indirectly through the pass implementation and OpenMP/vectorization tests.
