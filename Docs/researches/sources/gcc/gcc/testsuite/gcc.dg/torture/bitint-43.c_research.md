# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-43.c

## Purpose
- Validates generic bit builtins on unsigned and signed `_BitInt` values at 156 and 192 bits.
- Covers leading zeros, trailing zeros, count-leading-redundant-sign-bits, first-set-bit, parity, and popcount.

## Important APIs/Data Structures
- Wrapper helpers `clz*`, `ctz*`, `clrsb*`, `ffs*`, `parity*`, and `popcount*`
- Builtins exercised:
- `__builtin_clzg`
- `__builtin_ctzg`
- `__builtin_clrsbg`
- `__builtin_ffsg`
- `__builtin_parityg`
- `__builtin_popcountg`

## Control Flow
- Each wrapper forwards to a single builtin, sometimes supplying an explicit default result for zero inputs.
- `main` checks zero, all-ones, shifted masks, literal bit positions, and a few parity/popcount samples for both widths.

## Dependencies
- Width guards at 156 and 192 bits.
- `noipa`
- GCC generic bit builtins

## Integration Points
- Direct regression coverage for recently added generic builtin support on `_BitInt`.
- The explicit-default forms test the two-argument `clzg` and `ctzg` variants.

## Risks
- Zero-input behavior differs between one-argument and two-argument forms.
- `clrsb` on signed reinterpretations of crafted unsigned masks is easy to miscompile.
- Parity and popcount must agree with exact width, not a rounded machine mode.

## Test/Build Signals
- Runtime test for `target bitint`.
- Built with `-std=c23 -pedantic-errors`.
- Expensive optimized and LTO runs may be skipped.
