# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/signbit-2.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `signbit-2.c`. It centers on top-level functions `foo1`, `foo2`, `foo3`, `foo4`, and others; key operations through `vshr_n_s32`, `vneg_s32`, `vshrq_n_s32`, `vnegq_s32`, `vshrq_n_s16`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo1`, `foo2`, `foo3`, `foo4`, `foo5`, `foo6`
- Referenced external or forward-declared functions: `vshr_n_s32`, `vshrq_n_s32`, `vshrq_n_s16`, `vshr_n_s16`, `vshrq_n_s8`, `vshr_n_s8`
- Important data types: `int32x2_t`, `int32x4_t`, `int16x8_t`, `int16x4_t`, `int8x16_t`, `int8x8_t`
- Compiler builtins or ACLE intrinsics under test: `vshr_n_s32`, `vneg_s32`, `vshrq_n_s32`, `vnegq_s32`, `vshrq_n_s16`, `vnegq_s16`, `vshr_n_s16`, `vneg_s16`, `vshrq_n_s8`, `vnegq_s8`, `vshr_n_s8`, `vneg_s8`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O1 --save-temps" }`
- Referenced call targets or helper APIs: `vshr_n_s32`, `vneg_s32`, `vshrq_n_s32`, `vnegq_s32`, `vshrq_n_s16`, `vnegq_s16`, `vshr_n_s16`, `vneg_s16`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do assemble }`; `{ dg-options "-O1 --save-temps" }`; `{ dg-final { scan-assembler-times {\tcmgt\t} 6 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {\tcmgt\t} 6 } }`
- The source contains 6 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
