# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-3.c

## Purpose
This compile-only warning test exercises GCC's `-Walloc-size-larger-than` and negative-size diagnostics for calls to functions annotated with `alloc_size`. It uses many integer types and both single-argument and multiplicative size contracts.

## Important APIs/Data Structures
- `Many allocator prototypes annotated with `alloc_size (1)` or `alloc_size (1, 2)` across signed and unsigned integer types.`
- `Range-building helpers `unsigned_range`, `signed_range`, and `unsigned_anti_range` plus macros `UR`, `SR`, `UAR`, and `SAR`.`
- `Test functions that call the allocators with constants, ranges, and anti-ranges to provoke or avoid warnings.`

## Control Flow
The file defines attributed allocator declarations, helper functions that manufacture value ranges, and a large matrix of test callers. Some calls intentionally exceed the implied maximum object size or pass negative sizes and are annotated with warnings; other calls are deliberately safe and serve as non-regression coverage.

## Dependencies
Important harness options: `dg-options "-O2 -Wall" `.

## Integration Points
It ties the `alloc_size` attribute to GCC's object-size and value-range analysis in the middle end. The warnings depend on optimization-enabled range inference, which is why the file compiles with `-O2 -Wall`. The opening source comment frames the testcase as: PR c/77531 - __attribute__((alloc_size(1,2))) could also warn on multiplication overflow PR c/78284 - warn on malloc with very large arguments Test exercising the ability to detect and diagnose calls to allocation functions decorated with attribute alloc_size that either overflow or exceed the default maximum object size (with -Walloc-size-larger-than not explicitly specified)..

## Risks
This test is sensitive to the quality of GCC's range analysis. Improvements can legitimately change which warnings fire, while regressions can either lose warnings or introduce false positives.

## Test/Build Signals
The primary harness mode is `dg-do compile { target size32plus `. Diagnostic matching is part of the pass condition via 56 expected warning annotation(s).
