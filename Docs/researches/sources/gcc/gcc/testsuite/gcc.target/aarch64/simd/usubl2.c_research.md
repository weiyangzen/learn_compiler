# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/usubl2.c

## Purpose
- Intrinsic-focused AArch64 SIMD test that exercises vld1q_u8, vsubl_u8, vget_low_u8, vget_high_u8. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `void foo(int16_t *dst, const uint8_t *src0, const uint8_t *src1)`.
- Key intrinsics/builtins under test include `vld1q_u8`, `vsubl_u8`, `vget_low_u8`, `vget_high_u8`, `vst1q_s16`, `vreinterpretq_s16_u16`.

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
- Lane-oriented tests depend on compile-time constant propagation; unexpected folding changes can move failures between parser, semantic, and backend stages.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O2`.
- Post-build validation uses `scan-assembler "usubl\tv\[0-9\]+\.8h,\ v\[0-9\]+\.8b,\ v\[0-9\]+\.8b"`, `scan-assembler "usubl2\tv\[0-9\]+\.8h,\ v\[0-9\]+\.16b,\ v\[0-9\]+\.16b"`.
