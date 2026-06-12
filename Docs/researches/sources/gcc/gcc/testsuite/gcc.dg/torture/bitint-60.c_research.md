# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-60.c

## Purpose
This PR `tree-optimization/114040` regression checks overflow builtin behavior when a normal unsigned integer is multiplied by a 512-bit value and then queried with `__builtin_sub_overflow_p` using an `_BitInt(255)` probe type. The expected overflow predicate is false, so the helper returns zero.

## Important APIs/Data Structures
`foo(unsigned _BitInt(8671) x, unsigned y, unsigned _BitInt(512) z)` computes `__builtin_sub_overflow_p(y * z, 0, (unsigned _BitInt(255)) 0)`, multiplies that boolean by `x`, stores it in an `_BitInt(8671)` temporary `r`, and returns `r` as `unsigned`.

## Control Flow
When `__BITINT_MAXWIDTH__ >= 8671`, `main` calls `foo(1, 1, literal)` and aborts unless the returned value is zero.

## Dependencies
The file depends on huge-width `_BitInt`, overflow builtins, and mixed-width arithmetic conversions. It is built as a standard C23 torture test.

## Integration Points
This is a narrow middle-end regression around lowering overflow builtins whose operands are much wider than the probe type. It also checks conversion of the builtin’s boolean result into a giant `_BitInt`.

## Risks
If the compiler evaluates overflow in the wrong width or widens the probe type incorrectly, the predicate can flip to one and make the function return nonzero.

## Test/Build Signals
Success signal: `foo` returns `0`. Build signal: the helper is only compiled on targets supporting `_BitInt(8671)`.
