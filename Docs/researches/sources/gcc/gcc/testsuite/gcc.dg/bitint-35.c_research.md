# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-35.c

## Purpose
Diagnostic coverage for narrowing, sign-changing, and float/integer conversions involving `_BitInt` under `-Wconversion -Wfloat-conversion`.

## Important APIs/Data Structures
Function `foo(_Float32 x)` initializes many `_BitInt`, unsigned `_BitInt`, `int`, `unsigned int`, and `_Float32` variables from lossy or potentially lossy source values, each annotated with an expected warning.

## Control Flow
Single block of declaration initializers with no runtime behavior.

## Dependencies
Requires targets with `bitint`, `float32`, and `int32`, and uses `-std=c23 -Wconversion -Wfloat-conversion`.

## Integration Points
Exercises conversion diagnostics across `_BitInt`, standard integers, and floating types, including extremely wide values in the optional 575-bit path.

## Risks
Warning quality matters for real users. Losing or misclassifying one of these conversions would weaken GCC's diagnostics in ordinary code.

## Test/Build Signals
Compile-only signal through the expected warnings.
