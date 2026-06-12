# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/simd/eor3_d.c

## Purpose
- AArch64 AdvSIMD/ACLE coverage for `eor3_d.c`. It centers on top-level functions `bcax_s`, `bcax_h`, `bcax_b`; backend expectations encoded in DejaGnu scan directives.

## Important APIs/Data Structures
- Defined entry points: `bcax_s`, `bcax_h`, `bcax_b`
- Important data types: `uint32x2_t`, `uint16x4_t`, `uint8x8_t`
- Macro-level contract: `#define EOR3(x,y,z) ((x) ^ (y) ^ (z))`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `arm_neon.h`
- Compiler target controls: `#pragma GCC target "+sha3"`
- Harness-supplied build flags: `{ dg-options "-O2" }`
- Referenced call targets or helper APIs: `EOR3`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Tied to the AArch64 ACLE front end and AdvSIMD builtin mapping, because the source exercises NEON/SHA intrinsics via `arm_neon.h`.
- Uses `#pragma GCC target` state to switch architectural features inside a single translation unit, which couples it to option parsing and feature macro propagation.

## Risks
- Assembly-pattern checks are brittle: harmless instruction scheduling, register-allocation changes, or mnemonic aliasing can fail the test without a real semantic regression.
- Compile-time feature-macro expectations depend on exact target-option parsing; backend or preprocessor changes can break the test even when generated machine code remains correct.
- ACLE intrinsic wrappers rely on stable builtin naming and type lowering, so header or builtin signature churn can invalidate the source or shift which instruction sequence is accepted.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { scan-assembler-times {eor3\tv0.16b, v[0-9]+.16b, v[0-9]+.16b, v[0-9]+.16b} 3 } }`
- Post-build validation relies on: `{ dg-final { scan-assembler-times {eor3\tv0.16b, v[0-9]+.16b, v[0-9]+.16b, v[0-9]+.16b} 3 } }`
- The source contains 3 explicit `return` statements, reinforcing that most checks happen through emitted code shape rather than persistent runtime state.
