# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alloc_size-4.c

## Purpose
This compile-only warning test is the threshold-specific companion to `attr-alloc_size-3.c`. Instead of relying on the default object-size limit, it checks GCC's diagnostics against an explicit `-Walloc-size-larger-than=1234` setting.

## Important APIs/Data Structures
- `Allocator declarations annotated with `alloc_size` for `unsigned`, `int`, and `size_t` arguments.`
- `Range helpers `UR`, `SR`, `UAR`, and `SAR` tuned for the explicit threshold `-Walloc-size-larger-than=1234`.`
- `Test functions that deliberately probe negative ranges, oversize values, and multiplicative overflow cases.`

## Control Flow
The file declares attributed allocators and then calls them with carefully chosen constants and ranges. Warnings are expected when a size or product is negative, exceeds 1234 directly, or can only stay within bounds for a narrow anti-range.

## Dependencies
Important harness options: `dg-options "-O2 -Wall -Walloc-size-larger-than=1234" `.

## Integration Points
Like the sibling file, it exercises the connection between `alloc_size`, range propagation, and warning generation, but under a fixed user-supplied threshold. The opening source comment frames the testcase as: PR c/77531 - __attribute__((alloc_size(1,2))) could also warn on multiplication overflow PR c/78284 - warn on malloc with very large arguments Test exercising the ability to detect and diagnose calls to allocation functions decorated with attribute alloc_size that either overflow or exceed the maximum object size specified by -Walloc-size-larger-than..

## Risks
The exact set of warnings depends on optimizer-visible ranges and some target-specific value-range quirks, as shown by the architecture-conditional expectations in the file.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 25 expected warning annotation(s).
