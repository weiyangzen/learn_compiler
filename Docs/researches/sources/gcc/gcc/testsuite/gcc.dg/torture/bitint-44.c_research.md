# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-44.c

## Purpose
- Same generic bit-builtin coverage pattern as `bitint-43.c`, but at larger 512-bit and 523-bit widths.
- Ensures builtin semantics scale beyond even power-of-two widths.

## Important APIs/Data Structures
- Wrapper helpers `clz512`, `ctz512`, `clrsb512`, `ffs512`, `parity512`, `popcount512`
- Matching 523-bit wrappers with direct builtin forwarding
- Builtins under test are the same generic `*g` family used in `bitint-43.c`

## Control Flow
- Helper wrappers call the builtins directly.
- `main` exercises zero, all-ones, shifted values, single-bit literals, and parity/popcount samples, then repeats the same matrix for 523-bit values.

## Dependencies
- Width guards at 512 and 523 bits.
- `noipa`
- GCC generic bit builtins

## Integration Points
- Large-width regression test for builtin support on both power-of-two and odd widths.
- Important for backends that represent these widths through multiple machine words.

## Risks
- Odd-width handling at 523 bits can fail if GCC accidentally rounds to 512 or 576 bits internally.
- Zero-default forms and sign-redundancy counts are frequent edge cases.
- Popcount/parity must honor the true type width.

## Test/Build Signals
- `dg-do run` on `target bitint`.
- Uses `-std=c23 -pedantic-errors`.
- Expensive optimization and LTO runs may be skipped.
