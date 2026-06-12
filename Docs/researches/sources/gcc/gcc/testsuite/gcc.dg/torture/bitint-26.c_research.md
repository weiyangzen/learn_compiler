# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-26.c

## Purpose
- Simple ABI and return-value sanity test for passing and returning wide `_BitInt` scalars unchanged.
- Covers signed 135-bit and 575-bit returns plus unsigned 192-bit returns.

## Important APIs/Data Structures
- `test_135(_BitInt(135) x)`
- `test_192(unsigned _BitInt(192) x)`
- `test_575(_BitInt(575) x)`
- No aggregates or helper tables are needed beyond the literal arguments in `main`.

## Control Flow
- Each helper returns its input unchanged.
- `main` calls each helper with several representative literals and checks exact equality.

## Dependencies
- Width guards at 135, 192, and 575 bits.
- `noipa` keeps the call/return path explicit rather than trivially inlined.

## Integration Points
- Useful as a narrow regression test for calling convention, return slot handling, and literal materialization.
- Complements more complex arithmetic tests by isolating plain scalar transport.

## Risks
- Wide returns can be broken by ABI lowering even if arithmetic is correct elsewhere.
- Signedness mistakes in call lowering would be visible here because no intermediate computation masks them.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive test guards skip some optimized and LTO variants.
