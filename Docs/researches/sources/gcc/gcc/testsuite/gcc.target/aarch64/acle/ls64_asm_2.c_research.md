# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/ls64_asm_2.c

## Purpose
Provides a focused AArch64 regression or support test in the GCC testsuite.

## Important APIs/Data Structures
The file is intentionally small and relies mostly on testsuite directives plus target headers for its observable behavior.

## Control Flow
Control flow is mostly declarative and encoded through directives or preprocessor expansion rather than explicit runtime logic. Pragma-scoped target changes locally enable or disable architectural features for only part of the file, then restore the previous option state.

## Dependencies
Direct headers: `ls64_asm.c`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O" }`; `{ dg-final { scan-assembler-times {\tldp\t} 12 } }`; `{ dg-final { scan-assembler-times {\tstp\t} 4 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
