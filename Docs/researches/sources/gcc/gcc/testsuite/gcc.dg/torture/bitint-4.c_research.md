# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-4.c

## Purpose
- Broad unsigned `_BitInt` operator test for large 125-bit and 127-bit widths.
- Mirrors the smaller-width operator smoke tests while stressing multiword arithmetic and unsigned semantics.

## Important APIs/Data Structures
- `foo(unsigned _BitInt(125) a, unsigned _BitInt(127) b, unsigned _BitInt(125) *p, unsigned _BitInt(127) *q, float c)`
- Result array `q[41]`
- Golden array `qe[41]`

## Control Flow
- `foo` writes conversion, arithmetic, shift, comparison, logical, and bitwise results into fixed slots, then validates `switch (a)` against exact unsigned case labels.
- `main` seeds mutable slots, invokes `foo`, checks the scalar out-parameter, adjusts the size-dependent slot, and compares the whole output buffer to `qe`.

## Dependencies
- `_BitInt` support with `__BITINT_MAXWIDTH__ >= 128`.
- `noipa` keeps the helper visible to the backend.

## Integration Points
- End-to-end operator coverage for a large unsigned custom width.
- Useful for validating that the same generic lowering strategy works beyond native machine widths.

## Risks
- Unsigned shifts and compound assignments can expose incorrect count handling or truncation.
- `switch` on 125-bit unsigned values stresses case lowering with very large constants.
- Multiword multiplication and division appear alongside simpler operators, so one failure can indicate a specific arithmetic helper path.

## Test/Build Signals
- `dg-do run` with `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO configurations may be skipped.
