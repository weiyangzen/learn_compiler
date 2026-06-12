# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/facgt_constpool_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `facgt_constpool_1.c`. It centers on top-level functions `foo`, `vcagtq_f32`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`, `vcagtq_f32`
- Referenced external or forward-declared functions: `g`
- Important data types: `uint32x4_t`, `float32x4_t`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O" }`
- Referenced call targets or helper APIs: `g`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O" }`; `{ dg-final { scan-assembler-times {facgt\tv[0-9]+\.4s, v[0-9]+\.4s, v[0-9]+\.4s} 1 } }`; `{ dg-final { scan-assembler-not {\tfcmgt\t} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {facgt\tv[0-9]+\.4s, v[0-9]+\.4s, v[0-9]+\.4s} 1 } }`; `{ dg-final { scan-assembler-not {\tfcmgt\t} } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
