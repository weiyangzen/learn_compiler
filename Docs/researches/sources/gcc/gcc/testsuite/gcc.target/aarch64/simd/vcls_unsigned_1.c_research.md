# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vcls_unsigned_1.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vclsq_u16, vclsq_u8, vclsq_u32, vcls_u16. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int16x8_t test_16x8(uint16x8_t a), int8x16_t test_8x16(uint8x16_t a), int32x4_t test_32x4(uint32x4_t a), int16x4_t test_16x4(uint16x4_t a), int8x8_t test_8x8(uint8x8_t a), int32x2_t test32x2(uint32x2_t a)`.
- Key intrinsics/builtins under test include `vclsq_u16`, `vclsq_u8`, `vclsq_u32`, `vcls_u16`, `vcls_u8`, `vcls_u32`.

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
- Post-build validation uses `scan-assembler-times "cls\\tv\[0-9\]+\.8h, v\[0-9\]+\.8h" 1`, `scan-assembler-times "cls\\tv\[0-9\]+\.16b, v\[0-9\]+\.16b" 1`, `scan-assembler-times "cls\\tv\[0-9\]+\.4s, v\[0-9\]+\.4s" 1`, `scan-assembler-times "cls\\tv\[0-9\]+\.4h, v\[0-9\]+\.4h" 1`, plus 2 more final checks.
