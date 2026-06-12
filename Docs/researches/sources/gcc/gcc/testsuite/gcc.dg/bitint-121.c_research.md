# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-121.c

## Purpose
Runtime regression for stack-protected functions that use `_BitInt(129)` temporaries and `__builtin_stdc_rotate_right` with a zero shift count.

## Important APIs/Data Structures
Function `foo()` declares `_BitInt(129) b = 0` and `_BitInt(8) a = __builtin_stdc_rotate_right(huge_literal, b)`, then returns `b`. `main` calls `foo` and aborts if the result changes.

## Control Flow
The helper computes a rotated 8-bit value from a 129-bit literal but returns the original zero-valued `b`. `main` confirms that stack protector setup and variable coalescing do not corrupt the `_BitInt` local.

## Dependencies
Requires `bitint && fstack_protector`, `-O0 -ftree-coalesce-vars -fstack-protector-strong`, and `__BITINT_MAXWIDTH__ >= 129` for the active path.

## Integration Points
Exercises frontend builtin support, stack protector instrumentation, and low-optimization code generation with wide locals.

## Risks
This kind of test usually protects against frame-layout or temporary-clobber bugs introduced by security instrumentation.

## Test/Build Signals
Runtime signal. The only accepted result is zero.
