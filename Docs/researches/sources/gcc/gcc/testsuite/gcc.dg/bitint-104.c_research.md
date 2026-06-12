# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-104.c

## Purpose
Regression test for subtracting a shifted wide bit-field into an even wider accumulator when forward propagation is disabled.

## Important APIs/Data Structures
Optional `struct S { _BitInt(31) : 6; _BitInt(513) b : 241; } s;`, global `_BitInt(4139) a;`, and `foo` with `int i = 0; a -= s.b << i;`.

## Control Flow
The active path has one local shift-count variable and one subtraction assignment.

## Dependencies
Requires `-std=c23 -O -fno-tree-forwprop` and `__BITINT_MAXWIDTH__ >= 4139`.

## Integration Points
Targets middle-end handling of wide shifts and widening arithmetic when some simplification passes are disabled.

## Risks
Disabling `forwprop` suggests a prior pass-order bug. This test ensures later passes still see a safe representation of the shift and subtraction.

## Test/Build Signals
Compile-only signal.
