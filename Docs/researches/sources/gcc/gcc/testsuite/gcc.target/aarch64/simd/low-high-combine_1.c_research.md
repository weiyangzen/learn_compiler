# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/low-high-combine_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `low-high-combine_1.c`; the source comment describes it as foo_le: { target aarch64_little_endian } ret. It centers on top-level functions `foo_le`, `foo_be`; key operations through `vcombine_s32`, `vget_low_s32`, `vget_high_s32`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo_le`, `foo_be`
- Referenced external or forward-declared functions: `vcombine_s32`
- Important data types: `int32x4_t`
- Compiler builtins or ACLE intrinsics under test: `vcombine_s32`, `vget_low_s32`, `vget_high_s32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-additional-options "-O" }`
- Referenced call targets or helper APIs: `vcombine_s32`, `vget_low_s32`, `vget_high_s32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-O" }`; `{ dg-final { check-function-bodies " " "" "" } }`
- Post-build validation relies on: `{ dg-final { check-function-bodies " " "" "" } }`
- The source contains 2 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
