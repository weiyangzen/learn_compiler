# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/calloc-2.c

## Purpose
Preserves explicit memset calls when intervening nonzero stores or loop structure mean the optimizer cannot subsume them into calloc.

## Important APIs/data structures
Local entry points are f, __builtin_calloc, __builtin_memset, g, __builtin_malloc. the key builtins under test are __builtin_calloc, __builtin_memset, __builtin_malloc.

## Control flow
These tests revolve around one or two tiny allocation helpers. Loops and null checks only appear when they affect whether a `malloc` plus zeroing sequence is equivalent to `calloc` or whether later zeroing can be removed safely. Observed control-flow markers in the source: 0 `if`, 0 `for`, 1 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-times "malloc" 1 "optimized", scan-tree-dump-times "calloc" 1 "optimized", scan-tree-dump-times "memset" 2 "optimized"

## Risks
These files guard against both directions of allocation optimization failure: missing profitable malloc-to-calloc combines and incorrect removal of zeroing that is still semantically required.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump-times "malloc" 1 "optimized", scan-tree-dump-times "calloc" 1 "optimized", scan-tree-dump-times "memset" 2 "optimized".
