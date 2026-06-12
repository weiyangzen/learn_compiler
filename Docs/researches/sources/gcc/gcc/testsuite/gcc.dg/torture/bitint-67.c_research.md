# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-67.c

## Purpose
This PR `tree-optimization/114425` regression checks the interaction between `__builtin_add_overflow_p`, very wide `_BitInt(2000)` multiplication, and narrowing back to `unsigned`. The expected result is `1`, meaning the overflow predicate is true while the product contributes zero.

## Important APIs/Data Structures
Globals `a`, `b`, and `c` are `_BitInt(8)`, `_BitInt(300)`, and `_BitInt(2000)`, all zero-initialized. `foo(_BitInt(2000) d)` computes `int o = __builtin_add_overflow_p(d, 0, b); _BitInt(2000) m = c * a; unsigned u = m; return u + o;`.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 2000`, `main` calls `foo` with one giant negative literal and aborts unless the returned value is exactly `1`.

## Dependencies
The file depends on `_BitInt` overflow builtin semantics across mismatched operand/result widths, plus conversion of a huge `_BitInt` temporary to `unsigned`.

## Integration Points
This is a middle-end regression around overflow analysis and constant-folding through dead-looking arithmetic (`c * a` is zero because both globals default to zero).

## Risks
If the builtin evaluates overflow in the wrong width or the optimizer mishandles the zero product path, the final sum will differ from `1`.

## Test/Build Signals
Success signal: `foo` returns `1`. Build signal: the check is disabled on targets below 2000-bit support.
