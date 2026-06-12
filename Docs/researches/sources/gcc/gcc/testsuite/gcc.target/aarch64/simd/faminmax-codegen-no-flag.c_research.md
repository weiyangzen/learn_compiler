# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/faminmax-codegen-no-flag.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `faminmax-codegen-no-flag.c`; the source comment describes it as test_vamax_f16: fabs v1.4h, v1.4h fabs v0.4h, v0.4h fmaxnm v0.4h, v0.4h, v1.4h ret. It centers on top-level functions `test_vamax_f16`, `test_vamaxq_f16`, `test_vamax_f32`, `test_vamaxq_f32`, and others; key operations through `__builtin_fabsf16`, `__builtin_fmaxf16`, `__builtin_fabsf32`, `__builtin_fmaxf32`, `__builtin_fabsf64`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_vamax_f16`, `test_vamaxq_f16`, `test_vamax_f32`, `test_vamaxq_f32`, `test_vamaxq_f64`, `test_vamin_f16`, `test_vaminq_f16`, `test_vamin_f32`, `test_vaminq_f32`, `test_vaminq_f64`
- Important data types: `float16x4_t`, `float16x8_t`, `float32x2_t`, `float32x4_t`, `float64x2_t`
- Compiler builtins or ACLE intrinsics under test: `__builtin_fabsf16`, `__builtin_fmaxf16`, `__builtin_fabsf32`, `__builtin_fmaxf32`, `__builtin_fabsf64`, `__builtin_fmaxf64`, `__builtin_fminf16`, `__builtin_fminf32`, `__builtin_fminf64`

## Control Flow
- Function flow is mostly straight-line with 10 explicit loops; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Compiler target controls: `#pragma GCC target "+nosve"`
- Harness-supplied build flags: `{ dg-additional-options "-O3 -ffast-math -march=armv9-a" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.
- Touches GCC internal builtin expansion through `__builtin_fabsf16`, `__builtin_fmaxf16`, `__builtin_fabsf32`, `__builtin_fmaxf32`, `__builtin_fabsf64`, `__builtin_fmaxf64`.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-O3 -ffast-math -march=armv9-a" }`; `{ dg-final { check-function-bodies " " "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" } }`
- The source contains 10 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
