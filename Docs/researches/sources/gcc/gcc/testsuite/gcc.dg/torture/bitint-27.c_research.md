# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-27.c

## Purpose
- Tests `switch` lowering for signed and unsigned `_BitInt` case labels across several large widths.
- Includes exact cases, grouped contiguous cases, and default handling.

## Important APIs/Data Structures
- Global `int expected`
- `test(int x, int y, int z)` validates which branch fired.
- `test_135`, `test_192`, `test_574`, `test_575` cover different switch shapes.
- Static arrays in `main` drive branch selection.

## Control Flow
- `test_135`, `test_574`, and `test_575` call `test(...)` from each matched case.
- `test_192` returns `1` for a sparse but partly contiguous set of unsigned cases and `0` otherwise.
- `main` sets `expected`, iterates through prepared inputs, and checks return values or branch identity.

## Dependencies
- `_BitInt` width guards at 135, 192, 574, and 575 bits.
- `noipa` preserves the switch bodies.

## Integration Points
- Targets front-end constant handling for `_BitInt` case labels and backend generation of jump tables, trees, or compare chains.
- Useful for validating sparse-case lowering with values much larger than native words.

## Risks
- Case comparison can break if constants are truncated or sign-extended incorrectly.
- Range compression for clustered cases may fail differently for signed and unsigned operands.
- The default path must remain distinct from nearby large constants.

## Test/Build Signals
- Runtime test under `-std=c23 -pedantic-errors`.
- Requires `target bitint`.
- Expensive optimization and LTO runs may be skipped.
