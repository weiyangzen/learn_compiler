# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfnmadd_d.c

## Purpose
This file tests the negated fused multiply-add family for LASX double-precision lanes. It validates both `__lasx_xvfnmadd_d` and `__lasx_xvfnmsub_d`, where sign handling is the core semantic risk.

## Important APIs/data structures
- `__lasx_xvfnmadd_d(__m256d, __m256d, __m256d)`: negated fused multiply-add.
- `__lasx_xvfnmsub_d(__m256d, __m256d, __m256d)`: negated fused multiply-subtract.
- `__m256d`: vector carrier for all three operands and the expected result.
- `ASSERTEQ_64`: exact lane result comparison.

## Control flow
The file’s `main` is split into two consecutive phases. The first phase tests `xvfnmadd_d` with many cases where multiplication collapses because one operand is zero, making the expected sign and addend handling easier to observe. It also uses all-ones, negative-looking payloads, infinity-like encodings, and selected small finite values. The second phase does the same for `xvfnmsub_d`. Every test case explicitly writes all operands, writes the expected output, calls the intrinsic, and asserts exact equality.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration points
This source is a close relative of `lasx-xvfmadd_d.c`, but it exercises the sign-negated fused arithmetic paths that are easy to mis-lower in a backend. It therefore integrates with the same fused-operation machinery while targeting a more failure-prone subset of the instruction family.

## Risks
- Negated fused operations combine operand-order sensitivity with sign inversion, so a failure can arise from multiple backend mistakes at once.
- The file frequently expects signed-zero-like outputs such as `0x8000000000000000`, meaning it is sensitive not just to numeric magnitude but to exact sign-bit preservation.
- As in sibling arithmetic tests, many cases use zeros to isolate sign behavior; that helps debugging but does not fully stress hard rounding scenarios.

## Test/build signals
- Build signal: LASX negated fused arithmetic intrinsics must compile.
- Runtime signal: both `xvfnmadd_d` and `xvfnmsub_d` are validated through exact 64-bit lane comparisons.
- Sign-behavior signal: repeated expectations of negative-zero and sign-flipped outputs show this file is explicitly targeting the backend’s sign semantics, not merely fused arithmetic availability.
