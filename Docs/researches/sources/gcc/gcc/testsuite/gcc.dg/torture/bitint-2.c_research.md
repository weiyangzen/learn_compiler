# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-2.c

## Purpose
- Broad unsigned `_BitInt` operator smoke test for small non-power-of-two widths.
- Covers casts, arithmetic, shifts, increments, comparisons, bitwise operators, compound assignments, `sizeof`, ternary selection, and `switch` dispatch.

## Important APIs/Data Structures
- `foo(unsigned _BitInt(25) a, unsigned _BitInt(27) b, unsigned _BitInt(25) *p, unsigned _BitInt(27) *q, float c)`
- `q[41]` doubles as mutable input state and output/result buffer.
- `qe[41]` in `main` is the expected result table.

## Control Flow
- `foo` sequentially writes every result slot, then validates `switch (a)` against a small set of exact constants.
- `main` seeds mutable slots, calls `foo`, checks the scalar out-parameter, adjusts one size-dependent slot, then compares the full result array to `qe`.

## Dependencies
- C23 `_BitInt` support.
- `noipa` to keep the helper visible.

## Integration Points
- A compact end-to-end test of many front-end and backend operators on unusual unsigned widths.
- Useful for verifying that generic lowering paths still work when the type does not map to a native machine mode.

## Risks
- Shift counts are expressed through wide arithmetic, so count truncation bugs are possible.
- Compound assignments combine load, convert, operate, and store in one expression.
- `switch` on `_BitInt` case labels stresses constant folding and compare lowering.

## Test/Build Signals
- Runtime GCC torture test for `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Selected optimization and LTO runs are skipped unless expensive tests are enabled.
