# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_align-1.c

## Purpose
This compile-only optimization-oriented test supplies allocator alignment metadata to GCC through `alloc_align`. It is designed to exercise how that metadata informs aliasing and vectorization-friendly access patterns.

## Important APIs/Data Structures
- `Allocator declarations `my_alloc1` and `my_alloc2` using `__alloc_align__ (2)` and `alloc_align (1)`.`
- ``__restrict` output/input pointers populated from the attributed allocators.`
- `Loops in `test1` and `test2` that are structured to benefit from known alignment.`

## Control Flow
`test1` and `test2` allocate several arrays using constant and variable alignment arguments, then run simple arithmetic loops over the results. The file does not scan the output itself; it exists to keep the optimization path from regressing.

## Dependencies
Important harness options: `dg-options "-O3" `.

## Integration Points
It links function attributes on allocator declarations to the optimizer's reasoning about pointer alignment in later code. The opening source comment frames the testcase as: { dg-do compile }.

## Risks
Because there is no explicit dump oracle, regressions may appear as missed optimization opportunities rather than hard test failures elsewhere. The file is still valuable documentation of the intended use shape.

## Test/Build Signals
The primary harness mode is `dg-do compile `.
