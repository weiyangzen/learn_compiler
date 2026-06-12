# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/addp-same-low_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `addp-same-low_1.c`; the source comment describes it as foo: addp v0\.4s, v0\.4s, v0\.4s ret. It centers on top-level functions `foo`; key operations through `vpadd_s32`, `vget_low_s32`, `vget_high_s32`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`
- Referenced external or forward-declared functions: `vpadd_s32`
- Important data types: `int32x2_t`, `int32x4_t`
- Compiler builtins or ACLE intrinsics under test: `vpadd_s32`, `vget_low_s32`, `vget_high_s32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-additional-options "-O" }`
- Referenced call targets or helper APIs: `vpadd_s32`, `vget_low_s32`, `vget_high_s32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-O" }`; `{ dg-require-effective-target aarch64_little_endian }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
