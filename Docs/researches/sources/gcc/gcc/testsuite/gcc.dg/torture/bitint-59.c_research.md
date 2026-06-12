# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-59.c

## Purpose
This PR `tree-optimization/114038` file checks that `__builtin_mul_overflow_p` reports overflow when multiplying a 129-bit value by a 63-bit value. It protects a pure `_BitInt` overflow-detection path with no `__int128` involvement.

## Important APIs/Data Structures
The single helper `foo(unsigned _BitInt(63) x, unsigned _BitInt(129) y)` returns `__builtin_mul_overflow_p(y, x, 0)`. The literal `0` as the third argument leaves the result type to the builtin’s rules, which is part of the regression surface.

## Control Flow
If `__BITINT_MAXWIDTH__ >= 129`, `main` calls `foo(90, 0x8000...uwb)` and aborts unless the builtin reports overflow.

## Dependencies
The test depends on GCC’s overflow builtins and 129-bit `_BitInt` arithmetic. It is configured as a C23 runtime test through DejaGnu.

## Integration Points
This touches front-end typing of the builtin call and middle-end overflow reasoning for pure `_BitInt` operands. It complements `bitint-47.c`, which mixes in `__int128`.

## Risks
If the compiler narrows the operands, chooses the wrong result width, or folds the multiplication without overflow awareness, the predicate may return false and the regression escapes.

## Test/Build Signals
Success signal: the helper returns nonzero and `main` does not abort. Build signal: the entire check is disabled on targets with `_BitInt` max width below 129.
