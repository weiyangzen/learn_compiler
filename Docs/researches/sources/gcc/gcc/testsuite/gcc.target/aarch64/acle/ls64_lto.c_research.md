# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/ls64_lto.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__arm_ld64b, __arm_st64b, __arm_st64bv, __arm_st64bv0`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_ld64b`, `__arm_st64b`, `__arm_st64bv`, `__arm_st64bv0`. Top-level wrappers/helpers: `main(void)`. Important local data includes `d`, `x`.

## Control Flow
Execution is case-by-case through `main`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection. Where `main` exists, it usually just dispatches to one or more `exec_*` helpers and relies on check macros or `abort` for failure signaling.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-additional-options`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. The LTO-focused variant also covers link-time integration, not just per-translation-unit expansion.

## Risks
These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do link { target aarch64_asm_ls64_ok } }`; `{ dg-additional-options "-march=armv8.7-a+ls64 -flto" }`. Successful coverage here requires runtime execution in addition to successful compilation, usually on an AArch64 target, emulator, or simulator configured with the requested extensions.
