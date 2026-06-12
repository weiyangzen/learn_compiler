# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-54.c

## Purpose
This PR `tree-optimization/113614` regression checks division after converting a small signed `_BitInt(8)` value to an unsigned `_BitInt(256)` via unary minus. The expected result is zero, proving the conversion and divide are not simplified incorrectly.

## Important APIs/Data Structures
Globals `a`, `b`, and `c` are `_BitInt(8)` and default to zero. `foo(_BitInt(8) y, unsigned _BitInt(256) z)` computes `unsigned _BitInt(256) d = -y; z /= d; return z + a + b + c;`.

## Control Flow
`main` only runs the check when `__BITINT_MAXWIDTH__ >= 256`. It calls `foo(0xfwb, 0x24euwb)` and aborts unless the returned value is zero.

## Dependencies
The test depends on C23 `_BitInt`, signed-to-unsigned conversion rules, and wide unsigned division. DejaGnu runs it with the usual C23 torture options.

## Integration Points
This covers optimization of mixed signed/unsigned expressions where a small signed value is widened before division. It is relevant to fold-combine and value-range code that might replace the wide divisor with an incorrect small signed interpretation.

## Risks
If `-y` is misinterpreted as plain `15` instead of the modulo-`2^256` unsigned value derived from `-15`, `z / d` will not collapse to zero. That kind of bug would show up immediately here.

## Test/Build Signals
Success signal: `foo` returns `0`. Build signal: the guard around the function and call disables the regression on narrower targets.
