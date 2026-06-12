# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/vdup_n_1.c

## Purpose
- AArch64 Advanced SIMD scalar-to-vector duplication intrinsic coverage. It is an execute-time test that checks observable results rather than assembler alone. The test also inspects final assembly for specific AArch64 mnemonics.

## Important APIs/Data Structures
- Functions or generated entry points under test: wrap_vdup_n_mf8, test_vdup_n_mf8, wrap_vdupq_n_mf8, test_vdupq_n_mf8, wrap_vdup_n_f32, test_vdup_n_f32, wrap_vdupq_n_f32, test_vdupq_n_f32, wrap_vdup_n_f64, test_vdup_n_f64, wrap_vdupq_n_f64, test_vdupq_n_f64.
- Key intrinsics/builtins referenced directly: vdup_n_mf8, vst1_mf8, vdupq_n_mf8, vst1q_mf8, vdup_n_f32, vst1_f32, vdupq_n_f32, vst1q_f32, vdup_n_f64, vst1_f64, vdupq_n_f64, vst1q_f64, vdup_n_p8, vst1_p8.
- Assembler patterns/oracles: dup\\tv\[0-9\]+\.8b, w\[0-9\]+; dup\\tv\[0-9\]+\.16b, w\[0-9\]+; dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[0\\\]; dup\\tv\[0-9\]+\.4h, w\[0-9\]+; dup\\tv\[0-9\]+\.8h, w\[0-9\]+; dup\\tv\[0-9\]+\.8b, w\[0-9\]+ (expected 5x); dup\\tv\[0-9\]+\.16b, w\[0-9\]+ (expected 3x); dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[0\\\] (expected 1x); dup\\tv\[0-9\]+\.4h, w\[0-9\]+ (expected 3x); dup\\tv\[0-9\]+\.8h, w\[0-9\]+ (expected 3x).
- The test data structures are AArch64 NEON vector types such as float32x2_t, float32x4_t, float64x1_t, float64x2_t, int16x4_t, int16x8_t, int32x2_t, int32x4_t, int64x1_t, int64x2_t.

## Control Flow
- Control flow is split across small leaf helpers so GCC lowers each pattern in isolation: wrap_vdup_n_mf8, test_vdup_n_mf8, wrap_vdupq_n_mf8, test_vdupq_n_mf8, wrap_vdup_n_f32, test_vdup_n_f32, wrap_vdupq_n_f32, test_vdupq_n_f32.
- The source contains 26 explicit loop(s), which are the vectorizer or runtime-check focal point.
- Conditional checks appear 52 time(s), typically for early-break logic, lane validation, or abort-on-mismatch behavior.
- Failure paths terminate immediately through `abort`/`__builtin_abort`, which keeps the runtime oracle simple.

## Dependencies
- Direct includes: arm_neon.h.
- DejaGnu harness directives constrain execution and options: dg-do run; dg-options "-O1 --save-temps".
- The test depends on GCC exposing the expected AArch64 NEON builtin types and intrinsic declarations from `arm_neon.h`.

## Integration Points
- Backend instruction selection is an explicit integration point because the file asserts specific mnemonics or body regexes.
- Runtime integration includes libgcc/libc support for the generated binary and stable execution semantics on AArch64 hardware or simulator.

## Risks
- The oracle is sensitive to backend spelling and scheduling changes; harmless instruction-selection refactors can require testcase updates.
- Execute tests can miss latent codegen issues if the chosen input values do not cover corner cases such as signed overflow boundaries or NaN behavior.

## Test/Build Signals
- Harness mode/options: dg-do run; dg-options "-O1 --save-temps".
- Counted assembler expectations: `dup\\tv\[0-9\]+\.8b, w\[0-9\]+` x5; `dup\\tv\[0-9\]+\.16b, w\[0-9\]+` x3; `dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[0\\\]` x1; `dup\\tv\[0-9\]+\.4h, w\[0-9\]+` x3; `dup\\tv\[0-9\]+\.8h, w\[0-9\]+` x3; `dup\\tv\[0-9\]+\.2s, w\[0-9\]+` x2.
- Assembler/body expectations: `dup\\tv\[0-9\]+\.8b, w\[0-9\]+`; `dup\\tv\[0-9\]+\.16b, w\[0-9\]+`; `dup\\tv\[0-9\]+\.16b, v\[0-9\]+\.b\\\[0\\\]`; `dup\\tv\[0-9\]+\.4h, w\[0-9\]+`; `dup\\tv\[0-9\]+\.8h, w\[0-9\]+`; `dup\\tv\[0-9\]+\.2s, w\[0-9\]+`.
- A successful run means both compilation and runtime value checks passed without triggering `abort`.
