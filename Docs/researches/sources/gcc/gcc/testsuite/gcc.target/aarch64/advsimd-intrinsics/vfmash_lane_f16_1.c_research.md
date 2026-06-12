# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vfmash_lane_f16_1.c

## Purpose
This file checks scalar FP16 fused multiply-accumulate/subtract lane intrinsics against exact half-precision bit patterns. It uses source-local expected data rather than delegating all semantics to a generic template.

## Important APIs/Data Structures
Important APIs/data structures include expected-data tables such as `src3`; entry points `main`; tested intrinsics `vfmah_lane_f16`, `vfmah_laneq_f16`, `vfmsh_lane_f16`, `vfmsh_laneq_f16`. The file relies on the shared reference macros from `arm-neon-ref.h` and `compute-ref-data.h` when vector setup, storage, or comparison needs to be normalized across types.

## Control Flow
Control flow centers on `main`. The harness loads source buffers, executes the targeted intrinsic set, stores the result back to the shared `result` arrays or scalar temporaries, and then checks against precomputed expectations. In this file, repeated `CHECK_LANE` macro invocations drive lane-by-lane validation; mismatches terminate via `abort()`.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`. Feature gating comes from { dg-require-effective-target arm_v8_2a_fp16_scalar_hw; { dg-add-options arm_v8_2a_fp16_neon; { dg-skip-if "" { arm*-*-* }. This keeps unsupported variants out of the compile or runtime path.

## Integration Points
The integration point is GCC’s AdvSIMD testsuite harness: these files bind ACLE intrinsics to the shared reference buffers and checkers, so they simultaneously cover builtin lowering, vector tuple layout when relevant, and the observable result contract expected by DejaGnu runtime tests.

## Risks
The major risk is brittleness in exact bit-pattern expectations, especially for FP16/FMA cases and special floating-point values. Several files also compress repeated scenarios behind local macros, so a single macro mistake can skew many cases while still leaving the source visually repetitive.

## Test/Build Signals
Runtime test. `main` executes the local harness and treats any mismatch as fatal via `abort()` or a nonzero return path. Target/build directives present: { dg-require-effective-target arm_v8_2a_fp16_scalar_hw; { dg-add-options arm_v8_2a_fp16_neon; { dg-skip-if "" { arm*-*-* }.
