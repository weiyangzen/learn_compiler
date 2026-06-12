# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/calloc-5.c

## Purpose
Disables tree DSE so an otherwise removable zeroing memset remains visible after an intervening nonzero memset. The file header frames it as: PR tree-optimization/83821 - local aggregate initialization defeats strlen optimization Verify that with DSE disabled, a memset() call to zero out a subregion of memory allocated by calloc() is not eliminated after a non-zero byte is written into it using memset() in between the two calls.

## Important APIs/data structures
Local entry points are keep_memset_calls, __builtin_calloc, __builtin_memset. the key builtins under test are __builtin_calloc, __builtin_memset.

## Control flow
These tests revolve around one or two tiny allocation helpers. Loops and null checks only appear when they affect whether a `malloc` plus zeroing sequence is equivalent to `calloc` or whether later zeroing can be removed safely. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 1 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fno-tree-dse -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "malloc" "optimized", scan-tree-dump-times "_calloc \\\(" 1 "optimized", scan-tree-dump-times "_memset \\\(" 2 "optimized"

## Risks
These files guard against both directions of allocation optimization failure: missing profitable malloc-to-calloc combines and incorrect removal of zeroing that is still semantically required.

## Test/build signals
Modes: compile. Options: -O2 -fno-tree-dse -fdump-tree-optimized. Dump checks: scan-tree-dump-not "malloc" "optimized", scan-tree-dump-times "_calloc \\\(" 1 "optimized", scan-tree-dump-times "_memset \\\(" 2 "optimized".
