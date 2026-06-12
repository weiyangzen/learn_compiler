# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/calloc-4.c

## Purpose
Ensures zero-byte stores do not block elimination of later zeroing memsets on a calloc result. The file header frames it as: PR tree-optimization/83821 - local aggregate initialization defeats strlen optimization Verify that a memset() call to zero out a subregion of memory allocated by calloc() is eliminated even if a zero byte is written into it in between the two calls. See the calloc-2.c test that verifies that the memset() calls isn't eliminated if the written value is non-zero.

## Important APIs/data structures
Local entry points are elim_calloc_store_memset_1, __builtin_calloc, __builtin_memset, elim_calloc_store_memset_2. the key builtins under test are __builtin_calloc, __builtin_memset.

## Control flow
These tests revolve around one or two tiny allocation helpers. Loops and null checks only appear when they affect whether a `malloc` plus zeroing sequence is equivalent to `calloc` or whether later zeroing can be removed safely. Observed control-flow markers in the source: 0 `if`, 0 `for`, 0 `while`, and 2 `return`.

## Dependencies
`dg-do` modes: compile compiler options: -O2 -fdump-tree-optimized

## Integration points
The file integrates with the GCC testsuite through DejaGnu directives embedded beside the code, so diagnostics or dump patterns are part of the source contract rather than external harness logic. Final pass hooks scan dumps for: scan-tree-dump-not "malloc" "optimized", scan-tree-dump-times "_calloc \\\(" 2 "optimized", scan-tree-dump-not "_memset \\\(" "optimized"

## Risks
These files guard against both directions of allocation optimization failure: missing profitable malloc-to-calloc combines and incorrect removal of zeroing that is still semantically required.

## Test/build signals
Modes: compile. Options: -O2 -fdump-tree-optimized. Dump checks: scan-tree-dump-not "malloc" "optimized", scan-tree-dump-times "_calloc \\\(" 2 "optimized", scan-tree-dump-not "_memset \\\(" "optimized".
