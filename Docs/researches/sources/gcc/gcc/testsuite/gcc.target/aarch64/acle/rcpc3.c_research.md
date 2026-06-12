# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rcpc3.c

## Purpose
Provides a focused AArch64 regression or support test in the GCC testsuite.

## Important APIs/Data Structures
Notable macro scaffolding: `TEST_LDAP`, `TEST_LDAPQ`, `TEST_STL`, `TEST_STLQ`.

## Control Flow
Control flow is mostly declarative and encoded through directives or preprocessor expansion rather than explicit runtime logic.

## Dependencies
Direct headers: `stdint.h`, `arm_neon.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. Lane-oriented cases are susceptible to off-by-one errors and architecture-specific constraints on which lane indices are legal. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2 -march=armv8.2-a+rcpc3" }`; `{ dg-final { scan-assembler-times {ldap1\t\{v\d.d\}\[0\], \[x\d\]} 4 } }`; `{ dg-final { scan-assembler-times {ldap1\t\{v\d.d\}\[1\], \[x\d\]} 4 } }`; `{ dg-final { scan-assembler-times {stl1\t\{v\d.d\}\[0\], \[x\d\]} 4 } }`; `{ dg-final { scan-assembler-times {stl1\t\{v\d.d\}\[1\], \[x\d\]} 4 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
