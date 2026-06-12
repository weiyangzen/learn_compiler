# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-14.c

## Purpose
- Exercises `_BitInt` code generation for wide signed values at 256-bit and 575-bit widths.
- Focuses on absolute value, sign-mask based absolute value, min/max selection, and rotate-like shift/or sequences.

## Important APIs/Data Structures
- `test256(_BitInt(256) *p, _BitInt(256) *q, unsigned n)`
- `test575(_BitInt(575) *p, _BitInt(575) *q, unsigned n)`
- Input/output arrays `q*` and `p*` hold operands and computed results.
- `__builtin_abort()` is the failure path in `main`.

## Control Flow
- Each helper loads a few source elements, computes eight derived values, and stores them into the output array.
- `main` initializes fixed operand tables, runs each helper twice, and compares all produced elements against golden arrays.
- A mismatch aborts immediately.

## Dependencies
- C23 `_BitInt` support and `__BITINT_MAXWIDTH__` gating.
- `__attribute__((noipa))` to reduce interprocedural folding.
- No external headers.

## Integration Points
- This is a GCC testsuite runtime test driven by `dg-do run`.
- It validates lowering of wide compares, negation, shifts, and rotate idioms under optimization and LTO skip rules.

## Risks
- Rotate expressions depend on correct modulo handling of wide shift counts.
- The sign-mask absolute-value idiom stresses conversions between signed and unsigned wide integers.
- Edge values near the signed minimum could expose backend negation bugs.

## Test/Build Signals
- Requires `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Skips some expensive configurations and selected `-O0`, `-O2`, and `-flto` runs unless enabled.
