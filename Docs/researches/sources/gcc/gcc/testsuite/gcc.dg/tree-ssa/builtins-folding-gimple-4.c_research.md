# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtins-folding-gimple-4.c

## Purpose
Keeps the same non-elision requirements as gimple-3 while storing return values through a sink so `mempcpy` visibility matters too. The file header frames it as: PR 81908 - FAIL: gfortran.dg/alloc_comp_auto_array_2.f90 -O3 -g -m32 Test to verify that calls to memcpy et al. where the size is in a range with more than one valid value are not eliminated (this test complements builtins-folding-gimple-2.c).

## Important APIs/data structures
Local entry points are SHRT_MIN, INT_MIN, UNIQUE_FUNCNAME, FUNCNAME, AR, func. helper macros include SHRT_MAX, SHRT_MIN, INT_MAX, INT_MIN, UNIQUE_FUNCNAME, FUNCNAME, AR.

## Control flow
Control flow is intentionally simple: most files build one `main` or a macro-expanded set of tiny helpers whose only job is to expose foldable and non-foldable builtin calls to a specific dump stage. Observed control-flow markers in the source: 1 `if`, 0 `for`, 0 `while`, and 0 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -Wall -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "builtin_memcpy" 8 "optimized", scan-tree-dump-times "builtin_memmove" 2 "optimized", scan-tree-dump-times "builtin_mempcpy" 2 "optimized"

## Risks
The risk is either unsafe constant folding of library builtins in the presence of side effects or UB, or missed folding opportunities that should simplify obvious constant cases.

## Test/build signals
Modes: compile. Options: -O2 -Wall -fdump-tree-optimized. Dump checks: scan-tree-dump-times "builtin_memcpy" 8 "optimized", scan-tree-dump-times "builtin_memmove" 2 "optimized", scan-tree-dump-times "builtin_mempcpy" 2 "optimized".
