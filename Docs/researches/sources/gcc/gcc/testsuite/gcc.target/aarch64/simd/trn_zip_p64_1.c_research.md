# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/trn_zip_p64_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vtrn1q_p64, vtrn2q_p64, vuzp1q_p64, vuzp2q_p64. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `poly64x2_t foo(poly64x2_t a, poly64x2_t b), poly64x2_t foo1(poly64x2_t a, poly64x2_t b), poly64x2_t foo2(poly64x2_t a, poly64x2_t b), poly64x2_t foo3(poly64x2_t a, poly64x2_t b), poly64x2_t foo4(poly64x2_t a, poly64x2_t b), poly64x2_t foo5(poly64x2_t a, poly64x2_t b)`.
- Key intrinsics/builtins under test include `vtrn1q_p64`, `vtrn2q_p64`, `vuzp1q_p64`, `vuzp2q_p64`, `vzip1q_p64`, `vzip2q_p64`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O`.
- Post-build validation uses `scan-assembler-times {zip1\tv0.2d, v0.2d, v1.2d`, `scan-assembler-times {zip2\tv0.2d, v0.2d, v1.2d`.
