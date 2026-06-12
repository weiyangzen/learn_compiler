# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rwsr-gated-2.c

## Purpose
Exercises negative or feature-gating diagnostics around `__arm_wsr64, __arm_rsr64`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_wsr64`, `__arm_rsr64`. Top-level wrappers/helpers: `foo(uint64_t a)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-error`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-menable-sysreg-checking -march=armv8-a" }`; `{ dg-error "invalid system register name 'zcr_el1'" }`; `{ dg-error "invalid system register name 'smcr_el1'" }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
