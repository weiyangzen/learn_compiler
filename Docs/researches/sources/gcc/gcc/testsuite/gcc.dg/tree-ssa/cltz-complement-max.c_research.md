# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/cltz-complement-max.c

## Purpose
Uses count-to-zero loops to prove which post-loop bounds are tautological and which remain reachable for CLZ/CTZ-complement style patterns.

## Important APIs/data structures
Local entry points are PREC, clz_complement_count1, clz_complement_count2, ctz_complement_count1, ctz_complement_count2. helper macros include PREC, int.

## Control flow
Each helper counts bits with a small loop and then branches on a bound derived from the count. The optimizer is expected to prove some `else` arms unreachable while leaving the genuinely reachable ones in place. Observed control-flow markers in the source: 5 `if`, 0 `for`, 4 `while`, and 8 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fno-tree-loop-optimize -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "34567" 0 "optimized", scan-tree-dump-times "76543" 1 "optimized", scan-tree-dump-times "23456" 0 "optimized", scan-tree-dump-times "65432" 1 "optimized"

## Risks
The risk is incorrect range reasoning on bit-count loops, which would either leave dead code reachable or prove away a branch whose sentinel return value is still possible.

## Test/build signals
Modes: compile. Options: -O2 -fno-tree-loop-optimize -fdump-tree-optimized. Dump checks: scan-tree-dump-times "34567" 0 "optimized", scan-tree-dump-times "76543" 1 "optimized", scan-tree-dump-times "23456" 0 "optimized", scan-tree-dump-times "65432" 1 "optimized".
