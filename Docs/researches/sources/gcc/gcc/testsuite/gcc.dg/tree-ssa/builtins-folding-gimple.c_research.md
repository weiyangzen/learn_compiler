# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtins-folding-gimple.c

## Purpose
Mixes foldable and non-foldable string/memory builtin calls, including side effects, so optimized GIMPLE only removes the safe subset. The file header frames it as: MEMCHR.

## Important APIs/data structures
Local entry points are main, __builtin_malloc, __builtin_strcpy, __builtin_memchr, __builtin_strcmp, __builtin_strncmp, and 3 more. the key builtins under test are __builtin_malloc, __builtin_strcpy, __builtin_memchr, __builtin_abort, __builtin_strcmp, __builtin_strncmp, __builtin_strcasecmp, __builtin_strncasecmp, and 1 more. helper macros include SIZE.

## Control flow
Control flow is intentionally simple: most files build one `main` or a macro-expanded set of tiny helpers whose only job is to expose foldable and non-foldable builtin calls to a specific dump stage. Observed control-flow markers in the source: 37 `if`, 0 `for`, 0 `while`, and 1 `return`. Because the test is runnable, the source also uses `__builtin_abort`-guarded assertions to verify runtime equivalence in addition to dump checks.

## Dependencies
`dg-do` modes: run compiler options: -O1 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "__builtin_strcmp" "optimized", scan-tree-dump-not "__builtin_strcasecmp" "optimized", scan-tree-dump-not "__builtin_strncmp" "optimized", scan-tree-dump-not "__builtin_memchr" "optimized", and 2 more

## Risks
The risk is either unsafe constant folding of library builtins in the presence of side effects or UB, or missed folding opportunities that should simplify obvious constant cases.

## Test/build signals
Modes: run. Options: -O1 -fdump-tree-optimized. Dump checks: scan-tree-dump-not "__builtin_strcmp" "optimized", scan-tree-dump-not "__builtin_strcasecmp" "optimized", scan-tree-dump-not "__builtin_strncmp" "optimized", scan-tree-dump-not "__builtin_memchr" "optimized", and 2 more.
