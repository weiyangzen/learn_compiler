# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vadd_poly_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vadd_p8, vadd_p16, vadd_p64, vaddq_p8. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `poly8x8_t foo(poly8x8_t a, poly8x8_t b), poly16x4_t foo16(poly16x4_t a, poly16x4_t b), poly64x1_t foo64(poly64x1_t a, poly64x1_t b), poly8x16_t fooq(poly8x16_t a, poly8x16_t b), poly16x8_t fooq16(poly16x8_t a, poly16x8_t b), poly64x2_t fooq64(poly64x2_t a, poly64x2_t b), plus 1 more generated entry points`.
- Key intrinsics/builtins under test include `vadd_p8`, `vadd_p16`, `vadd_p64`, `vaddq_p8`, `vaddq_p16`, `vaddq_p64`, `vaddq_p128`.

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
- Post-build validation uses `scan-assembler-times "eor\\tv\[0-9\]+\.8b, v\[0-9\]+\.8b, v\[0-9\]+\.8b" 3`, `scan-assembler-times "eor\\tv\[0-9\]+\.16b, v\[0-9\]+\.16b, v\[0-9\]+\.16b" 3`, `scan-assembler-times "eor\\tx\[0-9\]+, x\[0-9\]+, x\[0-9\]+" 2`.
