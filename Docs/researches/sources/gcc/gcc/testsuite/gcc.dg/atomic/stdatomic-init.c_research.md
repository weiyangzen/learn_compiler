# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-init.c

## Purpose
This compile-and-dump test checks how the `atomic_init` macro lowers. Its key assertion is that every expansion becomes an `__atomic_store_*` with relaxed ordering and that no nonzero memory-order argument appears in the generated GIMPLE.

## Important APIs/Data Structures
- `Struct `Atomic` containing volatile atomic fields of 13 different standard atomic typedefs.`
- `Struct `Value` providing matching non-atomic lvalue sources.`
- ``atomic_init` exercised with both literals and lvalues.`

## Control Flow
`atomic_init_lit` and `atomic_init_lval` expand `atomic_init` across many standard atomic typedefs. The file never runs; instead, `dg-final` scans the GIMPLE dump to count relaxed stores and to reject any store call that carries a nonzero memory-order constant.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-fdump-tree-gimple -std=c11 -pedantic-errors" `.

## Integration Points
The testcase directly inspects GCC's lowering of a standard-library macro to builtin calls, making it an implementation test for front-end header integration and gimplification. The opening source comment frames the testcase as: Test the atomic_init generic function.  Verify that __atomic_store_N is called with the last argument of memory_order_relaxed (i.e., 0) for each invocation of the atomic_init() macro in the test and that there are no calls to __atomic_store_N with a non-zero last argument..

## Risks
The scan counts are intentionally exact, so even benign structural changes in lowering can require testcase updates. It is also a strong guard against accidentally over-serializing `atomic_init`.

## Test/Build Signals
The primary harness mode is `dg-do compile `. It also uses 2 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output.
