# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/shrn2subhn.c

## Purpose
- This test case checks that replacing a not+shift by a sub -1 works. The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `uint8x8_t neg_narrow_v8hi(uint16x8_t a), uint8x8_t neg_narrow_vsubhn_v8hi(uint16x8_t a), uint16x4_t neg_narrow_v4si(uint32x4_t a), uint16x4_t neg_narrow_vsubhn_v4si(uint32x4_t a), uint32x2_t neg_narrow_v2di(uint64x2_t a), uint32x2_t neg_narrow_vsubhn_v2di(uint64x2_t a)`.
- Key intrinsics/builtins under test include `vmvnq_u16`, `vshrn_n_u16`, `vdupq_n_u16`, `vsubhn_u16`, `vmvnq_u32`, `vshrn_n_u32`, `vdupq_n_u32`, `vsubhn_u32`, `vshrn_n_u64`, `vdupq_n_u64`, plus 1 additional calls.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- Dependencies are limited to the DejaGnu harness and the AArch64 NEON header surface.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Assembler scans connect this source to backend instruction selection, peepholes, or absence-of-instruction guarantees.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O1`.
- Post-build validation uses `scan-assembler-times "\\tsubhn\\t" 6`.
