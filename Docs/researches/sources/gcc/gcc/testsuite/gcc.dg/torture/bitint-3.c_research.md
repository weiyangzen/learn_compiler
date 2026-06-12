# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-3.c

## Purpose
- Broad signed `_BitInt` operator test for 125-bit and 128-bit operands.
- Exercises conversions, arithmetic, shifts, comparisons, bitwise operations, compound assignments, ternary selection, and `_BitInt` `switch` dispatch with negative values.

## Important APIs/Data Structures
- `foo(_BitInt(125) a, _BitInt(128) b, _BitInt(125) *p, _BitInt(128) *q, float c)`
- Result buffer `q[41]`
- Golden array `qe[41]` in `main`

## Control Flow
- `foo` fills result slots in a fixed order, then validates `switch (a)` against several exact signed literals.
- `main` primes mutable entries in `q`, invokes `foo`, checks the out-parameter `p`, adjusts the size-related slot, and compares the full array with `qe`.

## Dependencies
- `_BitInt` support with `__BITINT_MAXWIDTH__ >= 128`.
- `noipa` to avoid aggressive whole-function folding.

## Integration Points
- Signed analogue of the smaller unsigned smoke tests.
- Stresses signed division, right shift, negation-sensitive bitwise results, and signed case labels.

## Risks
- Right-shift semantics on signed wide integers are backend-sensitive.
- Compound assignments mix signed arithmetic and narrowing stores.
- Negative literal case labels and derived shift counts can expose sign-extension mistakes.

## Test/Build Signals
- Runtime test for `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO runs may be skipped.
