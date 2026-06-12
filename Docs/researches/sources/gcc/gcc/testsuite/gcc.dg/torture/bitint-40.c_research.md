# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-40.c

## Purpose
- Checks simple addition between narrower signed `_BitInt` operands and a 323-bit accumulator type.
- Ensures widening and sign extension are correct for both 318-bit and 117-bit addends.

## Important APIs/Data Structures
- `foo(_BitInt(318) x, _BitInt(323) y)`
- `bar(_BitInt(117) x, _BitInt(323) y)`
- `main` provides concrete wide literal pairs and expected sums.

## Control Flow
- Each helper returns `x + y`.
- `main` calls `foo` and `bar` twice each and aborts on the first mismatch.

## Dependencies
- `__BITINT_MAXWIDTH__ >= 323`
- `noipa` to avoid trivial inlining and folding.

## Integration Points
- Minimal regression test for sign extension and widening addition between differently sized signed `_BitInt` types.
- Useful when debugging backend addition mode selection.

## Risks
- If the narrower operand is extended incorrectly, the error will affect every result.
- The cases mix positive and negative operands, so sign handling is central.

## Test/Build Signals
- Runtime test on `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO runs may be skipped.
