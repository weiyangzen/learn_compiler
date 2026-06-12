# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-5.c

## Purpose
This compile-only warning test exercises `-Walloc-zero` on functions annotated with `alloc_size`. It checks that zero-size allocation requests are diagnosed broadly, while `returns_nonnull` allocators and plain `alloca(0)` follow the intended exceptions.

## Important APIs/Data Structures
- `Many allocator declarations annotated with `alloc_size`, plus `_nonnull` variants annotated `returns_nonnull`.`
- `Test functions grouped by integer type and a final `test_alloca` case.`
- `Warnings are expected for zero-size allocations, except for `returns_nonnull` functions and plain `alloca(0)`.`

## Control Flow
Each `test_*` function calls one-argument and two-argument allocators with constants, variables later forced to zero, and mixed zero/nonzero pairs. The later helpers verify that analogous calls to `returns_nonnull` functions suppress the warning and that `alloca(0)` only triggers the unrelated `warn_unused_result` diagnostic.

## Dependencies
Important harness options: `dg-options "-O1 -Wall -Walloc-zero" `.

## Integration Points
It validates the use of `alloc_size` metadata by the zero-allocation warning machinery and shows how that logic composes with other attributes such as `returns_nonnull`. The opening source comment frames the testcase as: PR c/78284 - warn on malloc with very large arguments Test exercising the ability to detect and diagnose calls to allocation functions decorated with attribute alloc_size that attempt to allocate zero bytes.  For standard allocation functions the return value is implementation-defined and so relying on it may be a source of bugs..

## Risks
False positives are a risk whenever value-range analysis loses track of nonzero information. The exception cases are especially important because over-warning on them would reduce the usefulness of the attribute analysis.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 64 expected warning annotation(s).
