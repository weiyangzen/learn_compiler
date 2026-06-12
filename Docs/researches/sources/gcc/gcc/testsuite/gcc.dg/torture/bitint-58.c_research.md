# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-58.c

## Purpose
This PR `tree-optimization/113849` regression checks comparison lowering for an expression that shifts a 511-bit operand by 510 bits and compares the result to a zero-initialized 512-bit global. The expected boolean result is true, producing integer output `1`.

## Important APIs/Data Structures
Global `signed char c` and global `unsigned _BitInt(512) b` default to zero. `foo(unsigned _BitInt(511) a, int *x)` computes `int z = (a << 510) <= b; *x = z + c;`.

## Control Flow
`main` allocates an `int x`, calls `foo(2, &x)`, and aborts unless `x == 1`. Since `c` is zero, the test really checks the boolean comparison result.

## Dependencies
The file depends on wide left-shift semantics, comparison between 511-bit and 512-bit values after promotion, and standard C23 `_BitInt` support.

## Integration Points
This test is aimed at middle-end folding and relational lowering, especially when a shift nearly reaches the width boundary and the compare target is a larger type.

## Risks
An optimizer that assumes the shifted value is nonzero or mishandles the promotion to 512 bits can flip the comparison outcome. That immediately changes `x` from `1` to `0` and triggers the abort.

## Test/Build Signals
Success signal: `x` is exactly `1`. Build signal: no extra headers or helper libraries are needed beyond wide `_BitInt` support.
