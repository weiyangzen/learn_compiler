# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/rwsr-2.c

## Purpose
Exercises negative or feature-gating diagnostics around `__arm_rsr64, __arm_wsr64`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_rsr64`, `__arm_wsr64`. Top-level wrappers/helpers: `test_leading_zeros(void)`, `test_bounds(void)`. Important local data includes `b`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`, `dg-error`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-std=c2x -O3 -march=armv8-a" }`; `{ dg-error "invalid system register name 's1_2_c03_c04_5'" }`; `{ dg-error "invalid system register name 's4_2_c3_c4_5'" }`; `{ dg-error "invalid system register name 's1_8_c3_c4_5'" }`; `{ dg-error "invalid system register name 's1_2_c16_c4_5'" }`; `{ dg-error "invalid system register name 's1_2_c3_c16_5'" }`; `{ dg-error "invalid system register name 's1_2_c3_c4_8'" }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
