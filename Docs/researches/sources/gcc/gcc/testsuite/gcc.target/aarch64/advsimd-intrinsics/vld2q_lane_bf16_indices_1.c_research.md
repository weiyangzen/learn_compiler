# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vld2q_lane_bf16_indices_1.c

## Purpose
This file is a negative compile test for the ACLE lane-load intrinsic `vld2q_lane_bf16`. It checks that GCC rejects out-of-range immediate lane operands for `bfloat16x8x2_t` rather than silently accepting invalid indices.

## Important APIs/Data Structures
The important surface area is the wrapper `f_vld2q_lane_bf16`, the tuple return type `bfloat16x8x2_t`, the intrinsic call `vld2q_lane_bf16`, and the DejaGnu directives that attach expected diagnostics to specific lines. The invalid bounds encoded here are `8 out of range 0 - 7`, `-1 out of range 0 - 7`.

## Control Flow
Control flow is intentionally trivial: `f_vld2q_lane_bf16` declares `res`, calls `vld2q_lane_bf16` once with an upper-bound violation and once with `-1`, and then returns `res`. Because both bad calls are annotated with `dg-error`, the compile step passes only when the front end emits both diagnostics.

## Dependencies
Dependencies are limited to `arm_neon.h` and the DejaGnu driver directives { dg-do compile; { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" }; { dg-require-effective-target arm_v8_2a_bf16_neon_ok; { dg-add-options arm_v8_2a_bf16_neon; { dg-error "lane 8 out of range 0 - 7" "" { target *-*-* } 0; { dg-error "lane -1 out of range 0 - 7" "" { target *-*-* } 0. No local helper headers or runtime support are used.

## Integration Points
This test plugs into GCC’s AArch64/Arm ACLE intrinsic validation path. It specifically guards the constant-lane checking performed before instruction selection, so a regression here usually points at builtin argument-range validation rather than code generation.

## Risks
The test is brittle against diagnostic wording changes because the expected messages encode the numeric range text. It also does not exercise valid lanes or generated assembly, so it only covers the rejection path.

## Test/Build Signals
Compile-only DejaGnu test. Success is defined by the expected diagnostics appearing at the annotated call sites; there is no runtime path. Target/build directives present: { dg-do compile; { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" }; { dg-require-effective-target arm_v8_2a_bf16_neon_ok; { dg-add-options arm_v8_2a_bf16_neon; { dg-error "lane 8 out of range 0 - 7" "" { target *-*-* } 0; { dg-error "lane -1 out of range 0 - 7" "" { target *-*-* } 0.
