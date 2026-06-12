# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-rotr.c

## Purpose
This test verifies recognition of rotate-right idioms on 32-bit unsigned elements for both 128-bit and 256-bit vectorized loops, including variable-count and constant-count cases.

## Important APIs/Data Structures
- Global arrays `unsigned int a[8], b[8]`.
- Functions `test1` and `test2` use variable rotates based on `b[i]`.
- Functions `test3` and `test4` use constant rotate amounts expected to become immediate forms.

## Control Flow
- Each function loops over either 4 or 8 elements.
- The core idiom is `a[i] = a[i] >> k | a[i] << (32 - k)`, with `k` variable or constant `7`.
- Backend recognition should select `vrotr.w`/`xvrotr.w` or `vrotri.w`/`xvrotri.w`.

## Dependencies
- `-O2 -mlasx`.
- No helper headers.

## Integration Points
- Scalar idiom recognition test spanning LSX-width and LASX-width loop sizes.
- Validates rotate combine patterns rather than direct intrinsic mapping.

## Risks
- The idiom depends on unsigned semantics; rewriting it in the future could break recognizability.
- Presence checks do not guarantee all four functions used the ideal instruction form.

## Test/Build Signals
- Positive scans for `vrotr.w`, `xvrotr.w`, `vrotri.w ... 7`, and `xvrotri.w ... 7`.
- Compile-only.
