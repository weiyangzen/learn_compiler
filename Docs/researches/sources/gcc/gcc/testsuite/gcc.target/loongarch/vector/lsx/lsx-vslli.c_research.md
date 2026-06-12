# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslli.c

## Purpose
This file tests the immediate-form LSX left-shift family. It validates `__lsx_vslli_b`, `__lsx_vslli_h`, `__lsx_vslli_w`, and `__lsx_vslli_d` against hand-encoded expected results.

## Important APIs/data structures
- `__m128i`: active vector type for value inputs and expected outputs.
- `__lsx_vslli_b`, `__lsx_vslli_h`, `__lsx_vslli_w`, `__lsx_vslli_d`: immediate left-shift intrinsics under test.
- Literal shift amounts are embedded directly into the call sites, making immediate encoding the primary behavior under test.
- `ASSERTEQ_64(__LINE__, expected, actual)` verifies the 128-bit result.

## Control flow
`main` follows the usual pattern:
1. Initialize a source vector and expected vector.
2. Call an immediate left shift intrinsic with a literal shift count.
3. Check the result.

The file groups cases across all four lane widths and uses a larger number of assertions than `lsx-vsll.c`, reflecting the need to sample multiple immediate values per width.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC testsuite compile flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Complements the variable-count shift file `lsx-vsll.c`.
- Exercises the compiler path that must encode shift constants directly into LSX instructions.
- Runs in the common GCC LoongArch intrinsic regression harness.

## Risks
- Immediate range and masking semantics are only sampled, not exhaustively enumerated.
- Shift-result expectations can be difficult to maintain when lane widths change or new cases are added.
- The generator-style unused locals reduce readability during failure analysis.

## Test/build signals
- Runtime test using `-mlsx -w -fno-strict-aliasing`.
- Contains 39 `ASSERTEQ_64` checks.
- Covers immediate left shifts for all supported lane widths.
- Passing means immediate shift encoding and execution matched expected per-lane results for every sample.
