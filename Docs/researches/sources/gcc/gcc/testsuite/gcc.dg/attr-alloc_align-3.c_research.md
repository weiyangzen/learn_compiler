# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_align-3.c

## Purpose
This compile-and-dump test checks that GCC can exploit constant `alloc_align` metadata to prove low address bits are zero. The optimization evidence is the simplification of the masked result to `return 0`.

## Important APIs/Data Structures
- `Allocator declarations with constant and variable alignment parameters.`
- `Functions `test1` through `test6` returning low address bits of the allocated pointer.`
- `A `dg-final` optimized-tree scan expecting four `return 0` cases.`

## Control Flow
`test1` through `test4` call the attributed allocators with constant alignment 32 or 16 and then mask the returned pointer. `test5` and `test6` use variable alignment arguments and therefore should not fold the same way. The optimized dump must show exactly four `return 0` simplifications.

## Dependencies
Important harness options: `dg-options "-O2 -fdump-tree-optimized" `.

## Integration Points
It directly connects the `alloc_align` attribute to middle-end alignment reasoning and constant propagation. The opening source comment frames the testcase as: { dg-do compile }.

## Risks
The tree-dump oracle is intentionally implementation-aware. Optimizer refactors can change the printed form even when the underlying reasoning stays correct.

## Test/Build Signals
The primary harness mode is `dg-do compile `. It also uses 1 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output.
