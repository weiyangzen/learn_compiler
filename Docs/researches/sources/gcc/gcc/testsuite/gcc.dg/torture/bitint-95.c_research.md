# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-95.c

## Purpose
Checks a narrow but important interaction: `__builtin_mul_overflow` on a 192-bit operand feeding a 132-bit destination, followed by an atomic side effect that must only happen on the non-overflow path. The final right shift verifies the stored narrowed value.

## Important APIs/Data Structures
Global `int a` is the atomic counter target. Global `unsigned _BitInt(132) b` is the overflow-builtin destination. `foo(unsigned _BitInt(192) d)` multiplies by one through `__builtin_mul_overflow`, conditionally performs `__atomic_sub_fetch(&a, 1, 0)`, and returns `b >> 8` as an `unsigned _BitInt(128)`.

## Control Flow
`main` only executes the check when `_BitInt` width reaches 192. It calls `foo` with a constant that should fit the 132-bit destination, compares the shifted result against a known constant, and aborts on mismatch. If the builtin wrongly reports overflow, the atomic decrement path is skipped and the function behavior changes.

## Dependencies
The test depends on `_BitInt`, `__builtin_mul_overflow`, `__atomic_sub_fetch`, `__BITINT_MAXWIDTH__`, and `__builtin_abort`. It is a simple runtime harness without extra includes.

## Integration Points
This case ties together wide integer overflow detection, narrowing stores, and atomic builtins. It is useful for catching optimizer rewrites that incorrectly assume the multiply-by-one or the overflow test can be simplified away.

## Risks
Because only one constant case is exercised, the coverage is narrow, but it hits a sensitive combination of overflow classification and preserved side effects. A compiler bug could also hide in the shift/extraction of the 132-bit destination into a 128-bit return value.

## Test/Build Signals
`dg-do run` means the executable must return normally. The only explicit oracle is the shifted return-value comparison in `main`; there is no separate assertion on the global counter.
