# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sha2.h

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `sha2.h`. It centers on top-level functions `test_vsha512hq_u64`, `test_vsha512h2q_u64`, `test_vsha512su0q_u64`, `test_vsha512su1q_u64`; key operations through `vsha512hq_u64`, `vsha512h2q_u64`, `vsha512su0q_u64`, `vsha512su1q_u64`.

## Important APIs/Data Structures
- Defined entry points: `test_vsha512hq_u64`, `test_vsha512h2q_u64`, `test_vsha512su0q_u64`, `test_vsha512su1q_u64`
- Referenced external or forward-declared functions: `vsha512hq_u64`, `vsha512h2q_u64`, `vsha512su0q_u64`, `vsha512su1q_u64`
- Important data types: `uint64x2_t`
- Compiler builtins or ACLE intrinsics under test: `vsha512hq_u64`, `vsha512h2q_u64`, `vsha512su0q_u64`, `vsha512su1q_u64`

## Control Flow
- This header has no standalone harness entry; consumers include it to expose ACLE wrapper functions that return the intrinsic result directly.
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Referenced call targets or helper APIs: `vsha512hq_u64`, `vsha512h2q_u64`, `vsha512su0q_u64`, `vsha512su1q_u64`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- This file is not a standalone runnable test; build signals come from consumers that include it under the testsuite harness.
