# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vbfmlalbt_lane_f32_indices_1.c

## Purpose
This compile-only negative test intentionally passes invalid lane indices to `vbfmlaltq_lane_f32, vbfmlaltq_laneq_f32, vbfmlalbq_lane_f32, vbfmlalbq_laneq_f32`-style intrinsics. Its purpose is to lock down front-end diagnostics for out-of-range immediate operands.

## Important APIs/Data Structures
- Visible intrinsic entry points include `vbfmlaltq_lane_f32`, `vbfmlaltq_laneq_f32`, `vbfmlalbq_lane_f32`, `vbfmlalbq_laneq_f32`.
- Locally declared functions include `f_vbfmlaltq_lane_f32`, `f_vbfmlaltq_laneq_f32`, `f_vbfmlalbq_lane_f32`, `f_vbfmlalbq_laneq_f32`.

## Control Flow
- Each local function issues one or more intrinsic calls with deliberately invalid immediate lane values.
- Successful compilation is not expected; the test passes only when GCC emits the exact out-of-range diagnostics annotated by `dg-error` comments.

## Dependencies
- Direct includes: `arm_neon.h`.
- DejaGNU gating and options are embedded inline, for example `{ dg-do compile { target { aarch64*-*-* } } }`, `{ dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } }`, `{ dg-require-effective-target arm_v8_2a_bf16_neon_ok }`, `{ dg-add-options arm_v8_2a_bf16_neon }`, `{ dg-error "lane -1 out of range 0 - 3" "" { target *-*-* } 0 }`, `{ dg-error "lane 4 out of range 0 - 3" "" { target *-*-* } 0 }`.

## Integration Points
- This source integrates with the GCC AArch64 DejaGNU testsuite rather than production compiler code.
- The negative tests integrate with GCC front-end constant-immediate validation, not with the runtime reference harness.

## Risks
- These tests are brittle to diagnostic wording changes because success depends on matching the exact `dg-error` text and lane bounds.
- Coverage is target-dependent; unsupported FP16, BF16, dot-product, complex, or endianness configurations will skip the test entirely rather than exercising the code path.

## Test/Build Signals
- Build signal: the file is compile-only; success is determined by whether compilation emits or avoids the annotated diagnostics.
- Negative-test signal: the source expects specific out-of-range lane diagnostics and fails if GCC accepts the call or changes the message unexpectedly.
