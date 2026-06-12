# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/bic_orn_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `bic_orn_1.c`. It centers on top-level functions `bic_16b`, `orn_8b`; key operations through `vandq_s64`, `vreinterpretq_s64_s32`, `vmvnq_s32`, `vorr_s16`, `vreinterpret_s16_s32`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `bic_16b`, `orn_8b`
- Referenced external or forward-declared functions: `vandq_s64`, `vorr_s16`
- Important data types: `int64x2_t`, `int32x4_t`, `int16x4_t`, `int32x2_t`
- Compiler builtins or ACLE intrinsics under test: `vandq_s64`, `vreinterpretq_s64_s32`, `vmvnq_s32`, `vorr_s16`, `vreinterpret_s16_s32`, `vmvn_s32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O2" }`
- Referenced call targets or helper APIs: `vandq_s64`, `vreinterpretq_s64_s32`, `vmvnq_s32`, `vorr_s16`, `vreinterpret_s16_s32`, `vmvn_s32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { scan-assembler {\tbic\tv[0-9]+\.16b} } }`; `{ dg-final { scan-assembler {\torn\tv[0-9]+\.8b} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler {\tbic\tv[0-9]+\.16b} } }`; `{ dg-final { scan-assembler {\torn\tv[0-9]+\.8b} } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
