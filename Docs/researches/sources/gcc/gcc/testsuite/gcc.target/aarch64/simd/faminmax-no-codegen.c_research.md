# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/faminmax-no-codegen.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `faminmax-no-codegen.c`; the source comment describes it as test_abs_max_f16: fabs v1.4h, v1.4h fabs v0.4h, v0.4h fmax v0.4h, v0.4h, v1.4h ret. It centers on top-level functions `test_abs_max_f16`, `test_abs_maxnm_f16`, `test_abs_maxq_f16`, `test_abs_maxnmq_f16`, and others; key operations through `vmax_f16`, `vabs_f16`, `vmaxnm_f16`, `vmaxq_f16`, `vabsq_f16`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_abs_max_f16`, `test_abs_maxnm_f16`, `test_abs_maxq_f16`, `test_abs_maxnmq_f16`, `test_abs_max_f32`, `test_abs_maxnm_f32`, `test_abs_maxq_f32`, `test_abs_maxnmq_f32`, `test_abs_maxq_f64`, `test_abs_maxnmq_f64`, and additional helpers
- Referenced external or forward-declared functions: `vmax_f16`, `vmaxnm_f16`, `vmaxq_f16`, `vmaxnmq_f16`, `vmax_f32`, `vmaxnm_f32`, `vmaxq_f32`, `vmaxnmq_f32`, `vmaxq_f64`, `vmaxnmq_f64`, and others
- Important data types: `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `float64x2_t`
- Compiler builtins or ACLE intrinsics under test: `vmax_f16`, `vabs_f16`, `vmaxnm_f16`, `vmaxq_f16`, `vabsq_f16`, `vmaxnmq_f16`, `vmax_f32`, `vabs_f32`, `vmaxnm_f32`, `vmaxq_f32`, `vabsq_f32`, `vmaxnmq_f32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Compiler target controls: `#pragma GCC target "+nosve"`
- Harness-supplied build flags: `{ dg-additional-options "-O2 -ffast-math -march=armv9-a+faminmax" }`
- Referenced call targets or helper APIs: `vmax_f16`, `vabs_f16`, `vmaxnm_f16`, `vmaxq_f16`, `vabsq_f16`, `vmaxnmq_f16`, `vmax_f32`, `vabs_f32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-O2 -ffast-math -march=armv9-a+faminmax" }`; `{ dg-final { check-function-bodies " " "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" } }`
- The source contains 20 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
