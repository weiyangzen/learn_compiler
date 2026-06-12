# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sha1_1.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `sha1_1.c`. It centers on top-level functions `test_vsha1cq_u32`, `test_vsha1mq_u32`, `test_vsha1pq_u32`, `test_vsha1h_u32`, and others; key operations through `vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, and related calls; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `test_vsha1cq_u32`, `test_vsha1mq_u32`, `test_vsha1pq_u32`, `test_vsha1h_u32`, `test_vsha1su0q_u32`, `test_vsha1su1q_u32`
- Referenced external or forward-declared functions: `vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`
- Important data types: `uint32x4_t`
- Compiler builtins or ACLE intrinsics under test: `vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-march=armv8-a+sha2" }`
- Referenced call targets or helper APIs: `vsha1cq_u32`, `vsha1mq_u32`, `vsha1pq_u32`, `vsha1h_u32`, `vsha1su0q_u32`, `vsha1su1q_u32`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-march=armv8-a+sha2" }`; `{ dg-final { scan-assembler-times "sha1c\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1m\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1p\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1h\\ts" 1 } }`; `{ dg-final { scan-assembler-times "sha1su0\\tv" 1 } }`; `{ dg-final { scan-assembler-times "sha1su1\\tv" 1 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times "sha1c\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1m\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1p\\tq" 1 } }`; `{ dg-final { scan-assembler-times "sha1h\\ts" 1 } }`; `{ dg-final { scan-assembler-times "sha1su0\\tv" 1 } }`; `{ dg-final { scan-assembler-times "sha1su1\\tv" 1 } }`
- The source contains 6 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
