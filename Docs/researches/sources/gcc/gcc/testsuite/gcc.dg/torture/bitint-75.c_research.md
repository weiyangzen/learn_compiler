# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-75.c

## Purpose
This PR `middle-end/117847` regression checks that `__builtin_stdc_rotate_left` on a 512-bit unsigned `_BitInt` behaves correctly when the rotation count is zero. The output must equal the input bit-for-bit.

## Important APIs/Data Structures
The file defines `typedef unsigned _BitInt(512) B;` and a helper `foo(B a, int r)` that returns `__builtin_stdc_rotate_left(a, r)`.

## Control Flow
`main` constructs one 512-bit literal, calls `foo(a, 0)`, and aborts unless the returned value matches `a`.

## Dependencies
The test depends on C23 support for the `__builtin_stdc_rotate_left` builtin and correct lowering for a very wide unsigned `_BitInt` type.

## Integration Points
This targets builtin expansion and optimization around rotations, especially the degenerate zero-count case that optimizers often special-case.

## Risks
A buggy rotate expansion can still alter the value when the count is zero, especially if it normalizes the count incorrectly or materializes masks in the wrong width.

## Test/Build Signals
Success signal: rotated output equals the original constant. Build signal: the file is enabled only when `_BitInt(512)` is supported.
