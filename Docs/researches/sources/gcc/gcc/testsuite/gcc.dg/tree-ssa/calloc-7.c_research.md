# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/calloc-7.c

## Purpose
Prevents calloc conversion when zeroing depends on an unrelated control predicate. The file header frames it as: PR tree-optimization/83022

## Important APIs/data structures
Local entry points are f, __builtin_malloc, __builtin_memset, g. the key builtins under test are __builtin_malloc, __builtin_memset.

## Control flow
These tests revolve around one or two tiny allocation helpers. Loops and null checks only appear when they affect whether a `malloc` plus zeroing sequence is equivalent to `calloc` or whether later zeroing can be removed safely. Observed control-flow markers in the source: 2 `if`, 1 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "calloc" "optimized", scan-tree-dump-times "malloc" 2 "optimized", scan-tree-dump-times "memset" 2 "optimized"

## Risks
These files guard against both directions of allocation optimization failure: missing profitable malloc-to-calloc combines and incorrect removal of zeroing that is still semantically required.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump-not "calloc" "optimized", scan-tree-dump-times "malloc" 2 "optimized", scan-tree-dump-times "memset" 2 "optimized".
