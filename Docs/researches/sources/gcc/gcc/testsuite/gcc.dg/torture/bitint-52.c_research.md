# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-52.c

## Purpose
This PR `middle-end/113574` regression checks truncation and promotion rules when a one-bit unsigned `_BitInt` accumulator is updated from a larger shift-or expression. The expected result is that `a` stays zero.

## Important APIs/Data Structures
Global `unsigned _BitInt(1) a` is the accumulator and `unsigned _BitInt(8) b` is the secondary operand. `foo(unsigned _BitInt(16) x)` performs `a += (x << 2) | b`.

## Control Flow
`main` calls `foo(0xfef1uwb)` and aborts if `a` becomes nonzero. Because the low bit of the computed expression is zero, the one-bit destination should still hold zero after truncation.

## Dependencies
The file depends on `_BitInt` promotions, integral conversion back to width 1, and ordinary arithmetic code generation. It uses standard DejaGnu runtime directives for C23.

## Integration Points
This is aimed at middle-end simplification and type-lowering code that can accidentally widen a one-bit result permanently or mis-handle the truncation point.

## Risks
The primary risk is treating `_BitInt(1)` like a larger scalar during update or forgetting that the final store must preserve only one bit. Either mistake makes `a` nonzero and triggers the abort.

## Test/Build Signals
Success signal: `a` remains `0` after one call to `foo`. Build signal: no width guard is needed because the test only uses very small `_BitInt` sizes.
