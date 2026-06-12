# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vmmla.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vmmlaq_s32, vmmlaq_u32, vusmmlaq_s32. The file is executed as a `assemble` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `int32x4_t test_vmmlaq_s32(int32x4_t r, int8x16_t a, int8x16_t b), uint32x4_t test_vmmlaq_u32(uint32x4_t r, uint8x16_t a, uint8x16_t b), int32x4_t test_vusmmlaq_s32(int32x4_t r, uint8x16_t a, int8x16_t b)`.
- Key intrinsics/builtins under test include `vmmlaq_s32`, `vmmlaq_u32`, `vusmmlaq_s32`.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.
- Testsuite gating relies on effective-target checks: `arm_v8_2a_i8mm_ok`.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do assemble` is the primary mode signal.
- Build flags encoded in the test are `-march=armv8.2-a+i8mm -save-temps`.
- Feature gating is declared with `arm_v8_2a_i8mm_ok`.
- Post-build validation uses `scan-assembler-times {\tsmmla\tv[0-9]+.4s, v[0-9]+.16b, v[0-9]+.16b`, `scan-assembler-times {\tummla\tv[0-9]+.4s, v[0-9]+.16b, v[0-9]+.16b`, `scan-assembler-times {\tusmmla\tv[0-9]+.4s, v[0-9]+.16b, v[0-9]+.16b`.
