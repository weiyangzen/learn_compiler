# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rng_1.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__rndr, __rndrrs`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__rndr`, `__rndrrs`. Top-level wrappers/helpers: `test_rndr_no_stat(void)`, `test_rndr_error_check(void)`, `test_rndrrs_no_stat(void)`, `test_rndrrs_error_check(void)`. Important local data includes `fail`.

## Control Flow
Execution is case-by-case through `test_rndr_no_stat`, `test_rndr_error_check`, `test_rndrrs_no_stat`, `test_rndrrs_error_check`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-final`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. `dg-final` checks make the emitted assembler or pattern shape part of the tested interface.

## Risks
Assembler-pattern checks are brittle against benign backend changes such as register allocation, scheduling, or mnemonic formatting differences. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-O2 -march=armv8.5-a+rng" }`; `{ dg-final { scan-assembler-times "mrs\tx..?, RNDR\n" 2 } }`; `{ dg-final { scan-assembler-times "mrs\tx..?, RNDRRS\n" 2 } }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Post-build validation relies on textual inspection of emitted code, so codegen shape is part of the expected outcome.
