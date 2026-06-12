# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/vcvt_fpm.c

## Purpose
- test_vcvt1_bf16: msr fpmr, x0 bf1cvtl v0.8h, v0.8b ret The file is executed as a `compile` testsuite case.

## Important APIs/Data Structures
- Top-level test entry points are `bfloat16x8_t test_vcvt1_bf16(mfloat8x8_t a, fpm_t b), bfloat16x8_t test_high_vcvt1_bf16(mfloat8x16_t a, fpm_t b), bfloat16x8_t test_low_vcvt1_bf16(mfloat8x16_t a, fpm_t b), float16x8_t test_vcvt1_f16(mfloat8x8_t a, fpm_t b), float16x8_t test_high_vcvt1_f16(mfloat8x16_t a, fpm_t b), float16x8_t test_low_vcvt1_f16(mfloat8x16_t a, fpm_t b), plus 10 more generated entry points`.
- Key intrinsics/builtins under test include `vcvt1_bf16_mf8_fpm`, `vcvt1_high_bf16_mf8_fpm`, `vcvt1_low_bf16_mf8_fpm`, `vcvt1_f16_mf8_fpm`, `vcvt1_high_f16_mf8_fpm`, `vcvt1_low_f16_mf8_fpm`, `vcvt2_bf16_mf8_fpm`, `vcvt2_high_bf16_mf8_fpm`, `vcvt2_f16_mf8_fpm`, `vcvt2_high_f16_mf8_fpm`, plus 4 additional calls.

## Control Flow
- Each function is a direct wrapper around one intrinsic expression, keeping the generated assembly easy to match against `dg-final` expectations.

## Dependencies
- It depends on header inputs `arm_neon.h` for vector types, intrinsics, limits, or runtime helpers.

## Integration Points
- The file integrates with GCC's AArch64 testsuite by expressing expectations through `dg-*` directives rather than through project-internal APIs.
- Its primary compiler integration point is `arm_neon.h`, which lowers the source-level intrinsic calls into GCC builtin handling and backend patterns.
- `check-function-bodies` ties the source wrappers to exact or regex-based assembly bodies, so backend pattern selection is part of the observable contract.

## Risks
- Instruction-matching tests are sensitive to backend scheduling, register allocation, and pattern naming changes that preserve correctness but alter assembly text.

## Test/Build Signals
- `dg-do compile` is the primary mode signal.
- Build flags encoded in the test are `-O3 -march=armv9-a+fp8 -moverride=tune=cheap_fpmr_write`.
- Post-build validation uses `check-function-bodies "**" ""`.
