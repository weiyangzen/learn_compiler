# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-36.c

## Purpose
Stress test for warnings around unusual `_BitInt` usage: boolean contexts, pointer casts, implicit pointer/integer conversions, negative shifts, oversized shift counts, and division by zero.

## Important APIs/Data Structures
Function `foo(_BitInt(61) x, long long *y)` uses `__builtin_assume_aligned`, pointer-to-`_BitInt` casts around pointer width, assignments both with and without casts, and intentionally invalid shift/division expressions. External `ax` and `bar` support the expressions.

## Control Flow
The function is linear and intentionally side-effect light so the compiler reaches each warning site. The early `if (x << 15)` forces a boolean-context diagnostic.

## Dependencies
Requires `-std=c23 -fpermissive` plus a long warning-option list.

## Integration Points
Exercises warning paths shared between standard integers and `_BitInt`, especially where width-sensitive pointer conversions and shift diagnostics are involved.

## Risks
Because `_BitInt` widths can sit above or below pointer width, regressions may be target-specific. This file keeps those boundaries visible.

## Test/Build Signals
Compile-only signal with many expected warnings and no runtime execution.
