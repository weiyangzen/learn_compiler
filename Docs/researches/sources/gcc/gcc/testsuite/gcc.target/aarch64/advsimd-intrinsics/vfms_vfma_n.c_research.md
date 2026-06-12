# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vfms_vfma_n.c

## Purpose
This file compares vfms_n and vfma_n behavior for FP32 and FP64 across multiple lane groupings and scalar factors. It uses source-local expected data rather than delegating all semantics to a generic template.

## Important APIs/Data Structures
Important APIs/data structures include expected-data tables such as `expectedfms0`, `expectedfms1`, `expectedfms2`, `expectedfms3`, `expectedfma0`, `expectedfma1`; entry points `main`; tested intrinsics `vfms_n_f32`, `vst1_f32`, `vfma_n_f32`, `vfmsq_n_f32`, `vst1q_f32`, `vfmaq_n_f32`, `vfmsq_n_f64`, `vst1q_f64`, `vfmaq_n_f64`, `vfms_n_f64`. The file relies on the shared reference macros from `arm-neon-ref.h` and `compute-ref-data.h` when vector setup, storage, or comparison needs to be normalized across types.

## Control Flow
Control flow centers on `main`. The harness loads source buffers, executes the targeted intrinsic set, stores the result back to the shared `result` arrays or scalar temporaries, and then checks against precomputed expectations. In this file, bitwise floating-point comparison is done through `CHECK_FP`; the shared result buffers are reset between scenarios.

## Dependencies
Dependencies are `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`. Feature gating comes from local preprocessor guards such as `__ARM_FEATURE_FMA`, `__aarch64__`, or FP16 feature macros. This keeps unsupported variants out of the compile or runtime path.

## Integration Points
The integration point is GCC’s AdvSIMD testsuite harness: these files bind ACLE intrinsics to the shared reference buffers and checkers, so they simultaneously cover builtin lowering, vector tuple layout when relevant, and the observable result contract expected by DejaGnu runtime tests.

## Risks
The major risk is brittleness in exact bit-pattern expectations, especially for FP16/FMA cases and special floating-point values. Several files also compress repeated scenarios behind local macros, so a single macro mistake can skew many cases while still leaving the source visually repetitive.

## Test/Build Signals
Runtime test. `main` drives the harness and returns success only if all checks pass.
