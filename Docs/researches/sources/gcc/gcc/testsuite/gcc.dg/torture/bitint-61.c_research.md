# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-61.c

## Purpose
This companion PR `tree-optimization/114040` test checks propagation of an overflow predicate through several small integer conversions and additions, with a 511-bit operand mixed with normal scalar globals. The expected final unsigned result is zero.

## Important APIs/Data Structures
Globals `a`, `b`, `c`, `d`, `e`, and `f` cover `unsigned`, `signed char`, `short`, `long`, `__int128`, and `int`. `foo(_BitInt(3) x, unsigned _BitInt(511) y, unsigned *z)` computes an overflow predicate on `y ^ x`, narrows several sums through `_BitInt(2)`, and stores the final `unsigned` into `*z`.

## Control Flow
`main` calls `foo` with zero-initialized globals and one 511-bit literal, then aborts unless the stored result is zero.

## Dependencies
The file depends on both `_BitInt` and `__int128`, uses `-std=c23`, and requires `target { bitint && int128 }`. `noinline` is used to keep the helper boundary visible.

## Integration Points
This regression exercises conversion chains between `_BitInt`, ordinary integer types, and `__int128`, which is exactly where the middle end can lose track of signedness or narrowings.

## Risks
The biggest risk is mishandling the `_BitInt(2)` truncation or the overflow builtin result when folded into ordinary unsigned arithmetic. Any such mistake produces a nonzero store.

## Test/Build Signals
Success signal: local result `x` remains zero after the call. Build signal: the function is only compiled when 511-bit `_BitInt` support is present.
