# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vfmas_lane_f16_1.c

## Purpose
This file validates FP16 fused multiply-accumulate lane and laneq intrinsics, covering both 64-bit and 128-bit vector forms and all lane selections encoded in the file. It uses source-local expected data rather than delegating all semantics to a generic template.

## Important APIs/Data Structures
Important APIs/data structures include expected-data tables such as `expected0_static`, `expected1_static`, `expected2_static`, `expected3_static`, `expected0_laneq_static`, `expected1_laneq_static`; entry points `main`; tested intrinsics `vfma_lane_f16`, `vst1_f16`, `vfmaq_lane_f16`, `vst1q_f16`, `vfma_laneq_f16`, `vfmaq_laneq_f16`, `vfms_lane_f16`, `vfmsq_lane_f16`, `vfms_laneq_f16`, `vfmsq_laneq_f16`. The file relies on the shared reference macros from `arm-neon-ref.h` and `compute-ref-data.h` when vector setup, storage, or comparison needs to be normalized across types.

## Control Flow
Control flow centers on `main`. The harness loads source buffers, executes the targeted intrinsic set, stores the result back to the shared `result` arrays or scalar temporaries, and then checks against precomputed expectations. In this file, bitwise floating-point comparison is done through `CHECK_FP`; the shared result buffers are reset between scenarios.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`. Feature gating comes from { dg-require-effective-target arm_v8_2a_fp16_neon_hw; { dg-add-options arm_v8_2a_fp16_neon; { dg-skip-if "" { arm*-*-* }. This keeps unsupported variants out of the compile or runtime path.

## Integration Points
The integration point is GCC’s AdvSIMD testsuite harness: these files bind ACLE intrinsics to the shared reference buffers and checkers, so they simultaneously cover builtin lowering, vector tuple layout when relevant, and the observable result contract expected by DejaGnu runtime tests.

## Risks
The major risk is brittleness in exact bit-pattern expectations, especially for FP16/FMA cases and special floating-point values. Several files also compress repeated scenarios behind local macros, so a single macro mistake can skew many cases while still leaving the source visually repetitive.

## Test/Build Signals
Runtime test. `main` drives the harness and returns success only if all checks pass. Target/build directives present: { dg-require-effective-target arm_v8_2a_fp16_neon_hw; { dg-add-options arm_v8_2a_fp16_neon; { dg-skip-if "" { arm*-*-* }.
