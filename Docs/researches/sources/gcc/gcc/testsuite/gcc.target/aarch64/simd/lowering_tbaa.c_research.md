# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/lowering_tbaa.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `lowering_tbaa.c`; the source comment describes it as tests the TBAA information of lowered AArch64 SIMD loads.. It centers on top-level functions `__attribute__`, `main`; key operations through `vld1q_s32`, `vdupq_n_s32`, `__builtin_memcmp`, `__builtin_abort`.

## Important APIs/Data Structures
- Defined entry points: `__attribute__`, `main`
- Referenced external or forward-declared functions: `g`, `vld1q_s32`
- Important data types: `int32x4_t`
- Compiler builtins or ACLE intrinsics under test: `vld1q_s32`, `vdupq_n_s32`, `__builtin_memcmp`, `__builtin_abort`
- Attributes or ABI markers: `noipa`

## Control Flow
- Function flow is mostly straight-line with 1 conditional branch; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.
- `main` acts as the runtime verdict path when present; nonzero exits or trap calls would indicate semantic failure in a `dg-do run` configuration.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-save-temps -O2" }`
- Referenced call targets or helper APIs: `g`, `f`, `vld1q_s32`, `vdupq_n_s32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.
- Touches GCC internal builtin expansion through `__builtin_memcmp`, `__builtin_abort`.
- Also integrates with ABI-specific backend logic via attributes such as `noipa`.

## Risks
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- DejaGnu directives: `{ dg-do run }`; `{ dg-options "-save-temps -O2" }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
