# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/uhadd_1.c

## Purpose
Provides a focused AArch64 regression or support test in the GCC testsuite.

## Important APIs/Data Structures
Important local data includes `v1`, `v2`. Notable macro scaffolding: `FUSED_SIMD_UHADD`.

## Control Flow
Control flow is mostly declarative and encoded through directives or preprocessor expansion rather than explicit runtime logic.

## Dependencies
Direct headers: `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2" }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.8b,} 2 } }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.16b,} 2 } }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.4h,} 2 } }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.8h,} 2 } }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.2s,} 2 } }`; `{ dg-final { scan-assembler-times {\tuhadd\tv[0-9]+\.4s,} 2 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
