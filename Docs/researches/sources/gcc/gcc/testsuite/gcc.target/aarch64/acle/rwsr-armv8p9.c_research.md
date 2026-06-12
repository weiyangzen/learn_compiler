# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rwsr-armv8p9.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__arm_wsr64, __arm_rsr64`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_wsr64`, `__arm_rsr64`. Top-level wrappers/helpers: `readwrite_armv8p9a_sysregs(long long int a)`.

## Control Flow
Execution is case-by-case through `readwrite_armv8p9a_sysregs`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2 -march=armv8.9-a" }`; `{ dg-final { scan-assembler "msr\ts3_3_c9_c13_4, x0" } }`; `{ { dg-final { scan-assembler "s3_0_c10_c3_1" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_5_c10_c3_1" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_4_c10_c3_1" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_6_c10_c3_1" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_0_c5_c3_2" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_4_c3_c1_0" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_4_c3_c1_1" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_4_c3_c1_2" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_4_c3_c1_3" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_0_c0_c7_3" } }`; `{ { dg-final { scan-assembler "mrs\tx0, s3_0_c0_c7_4" } }`; .... The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
