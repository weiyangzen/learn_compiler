# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/faminmax-builtins-no-flag.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `faminmax-builtins-no-flag.c`. It centers on top-level functions `test`; key operations through `vamaxq_f32`.

## Important APIs/Data Structures
- Defined entry points: `test`
- Referenced external or forward-declared functions: `vamaxq_f32`
- Important data types: `float32x4_t`
- Compiler builtins or ACLE intrinsics under test: `vamaxq_f32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-additional-options "-march=armv9-a" }`
- Referenced call targets or helper APIs: `vamaxq_f32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-additional-options "-march=armv9-a" }`; `{ dg-error {ACLE function 'vamaxq_f32' requires ISA extension 'faminmax'} }`
