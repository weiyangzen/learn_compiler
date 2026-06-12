# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtins-folding-gimple-ub.c

## Purpose
Protects against over-aggressive folding in undefined-behavior and underdeclared-library cases, leaving the builtins visible in optimized dumps. The file header frames it as: MEMCHR.

## Important APIs/data structures
Local entry points are main, __builtin_memchr, strncmp. the key builtins under test are __builtin_memchr, __builtin_abort. helper macros include SIZE.

## Control flow
Control flow is intentionally simple: most files build one `main` or a macro-expanded set of tiny helpers whose only job is to expose foldable and non-foldable builtin calls to a specific dump stage. Observed control-flow markers in the source: 3 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -fpermissive -O1 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "__builtin_memchr" 2 "optimized" Diagnostic expectations in the source include 3 `dg-warning`, 0 `dg-bogus`, and 0 `dg-error` directives.

## Risks
The risk is either unsafe constant folding of library builtins in the presence of side effects or UB, or missed folding opportunities that should simplify obvious constant cases.

## Test/build signals
Modes: compile. Options: -fpermissive -O1 -fdump-tree-optimized. Dump checks: scan-tree-dump-times "__builtin_memchr" 2 "optimized". Inline expectations: 3 warning check(s), 0 bogus-warning check(s), 0 error check(s).
