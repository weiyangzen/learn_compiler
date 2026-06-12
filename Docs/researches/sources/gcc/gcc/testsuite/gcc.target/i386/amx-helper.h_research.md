# Research: sources/gcc/gcc/testsuite/gcc.target/i386/amx-helper.h

## Purpose
This file is a run-time test harness/helper header for x86 feature-gated runtime validation. Rather than being a standalone testcase body, it supplies shared setup, gating, and reference helpers consumed by multiple nearby tests.

## Important APIs/Data Structures
- adds AMX-oriented conversion and buffer-initialization helpers so the tile tests can build deterministic BF16/FP16/FP32/FP8 reference data.
- The central APIs are the target intrinsics `_ZMM`, `_ZMM_BF16`, `_ZMM_FP16`, `_bf16_f32`, `_bf16_max_tile_buffer`, `_f32_bf16`, `_f32_fp16`, `_fp16_f32`, `_fp16_max_tile_buffer`, `_fp16_max_tile_zero_buffer`, and additional target intrinsics, which are the direct surface being validated.
- Key callable units in the file are `make_f32_fp16()`, `make_fp16_f32()`, `init_fp16_max_tile_buffer()`, `init_fp16_max_tile_zero_buffer()`, `make_f32_bf16()`, `make_bf16_f32()`, `init_bf16_max_tile_buffer()`, `init_fp32_max_tile_buffer()`, which embody the operation sequence the test wants GCC to lower.
- Macros such as `AMX_HELPER_H_INCLUDED`, `COMPARE_ZMM`, `COMPARE_ZMM_BF16`, `COMPARE_ZMM_FP16` parameterize repeated cases or rename the test entrypoint for shared harness code.

## Control Flow
- Most functions are deterministic buffer initializers or bit-pattern conversion helpers; the control flow is dominated by nested loops that fill tile-sized matrices with reproducible reference values.
- Runtime validation ends in `abort()` when a computed register, tile, or memory result diverges from the precomputed reference.

## Dependencies
- Direct source dependencies are `immintrin.h` (Intel SIMD/AMX intrinsic declarations), `xmmintrin.h` (SSE helper types used by AMX helper conversions), `amx-check.h`.

## Integration Points
- The primary integration point is the GCC testsuite harness: `dg-do`, `dg-options`, `dg-require-effective-target`, and `dg-final` directives tell DejaGnu how to build and judge the file.
- It integrates with nearby helper headers: `amx-check.h`, `amx-helper.h`, which supply shared feature gating, data setup, or verification routines.
- It also integrates with GCC’s x86 builtin/intrinsic mapping layer, because the source-level intrinsic calls must lower to the instruction family named by the testcase.

## Risks
- AMX tests are sensitive to host capability, OS permission state, and exact tile-state conventions, so failures may reflect environment drift as well as compiler regressions.

## Test/Build Signals
- Runtime signal: success is silent, while mismatched results trip `abort()` or a memory comparison failure.
