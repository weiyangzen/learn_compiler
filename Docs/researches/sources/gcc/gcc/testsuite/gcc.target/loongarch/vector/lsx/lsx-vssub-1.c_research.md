# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vssub-1.c

## Purpose
This file checks signed saturating subtraction intrinsics for LSX. It covers byte, halfword, word, and doubleword element widths using many corner-case operand pairs.

## Important APIs/Data Structures
The central type is `__m128i`. The tested intrinsics are `__lsx_vssub_b`, `__lsx_vssub_h`, `__lsx_vssub_w`, and `__lsx_vssub_d`, with `ASSERTEQ_64` used to validate full vector results.

## Control Flow
`main` is a long sequence of setup-call-assert blocks. Each block populates the vector operands with literals, invokes one saturating subtract operation, and checks that clamping happened exactly where expected.

## Dependencies
The file includes `<lsxintrin.h>` and `../simd_correctness_check.h`. Its `dg-options` enable LSX and suppress warnings, while `-fno-strict-aliasing` keeps the cast-based initialization model from conflicting with optimization assumptions.

## Integration Points
The file is part of the LSX backend correctness suite and specifically exercises lowering of signed saturating arithmetic builtins. The per-width coverage helps catch bugs in pattern selection across multiple machine modes.

## Risks
Because the test data is manually curated, it is strongest on known edge cases such as overflows, underflows, and zero behavior, but weaker on exhaustive random coverage. It also assumes the backend's vector lane order matches the literal memory writes.

## Test/Build Signals
The test relies on successful LSX compilation plus runtime completion of `main`. Any mismatch prints a line-tagged diagnostic through `ASSERTEQ_64` and aborts the test.
