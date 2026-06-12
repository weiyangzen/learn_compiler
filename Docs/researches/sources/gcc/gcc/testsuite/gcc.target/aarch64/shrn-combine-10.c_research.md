# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/shrn-combine-10.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `shrn-combine-10.c`. It centers on top-level functions `foo`; key operations through `vshrn_high_n_u64`, `vshrn_n_u64`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `foo`
- Referenced external or forward-declared functions: `vshrn_high_n_u64`
- Important data types: `uint32x4_t`, `uint64x2_t`
- Compiler builtins or ACLE intrinsics under test: `vshrn_high_n_u64`, `vshrn_n_u64`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Direct includes: `arm_neon.h`
- Harness-supplied build flags: `{ dg-options "-O3 --save-temps --param=vect-epilogues-nomask=0" }`
- Referenced call targets or helper APIs: `vshrn_high_n_u64`, `vshrn_n_u64`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do assemble }`; `{ dg-options "-O3 --save-temps --param=vect-epilogues-nomask=0" }`; `{ dg-final { scan-assembler-times {\tuzp2\t} 1 } }`; `{ dg-final { scan-assembler-not {\tshrn\t} } }`; `{ dg-final { scan-assembler-not {\tshrn2\t} } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {\tuzp2\t} 1 } }`; `{ dg-final { scan-assembler-not {\tshrn\t} } }`; `{ dg-final { scan-assembler-not {\tshrn2\t} } }`
- The source contains 1 explicit `return` statement, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
