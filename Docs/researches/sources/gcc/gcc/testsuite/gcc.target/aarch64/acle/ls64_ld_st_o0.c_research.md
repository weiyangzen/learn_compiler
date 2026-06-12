# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/ls64_ld_st_o0.c

## Purpose
Validates AArch64 ACLE/code-generation coverage for `__arm_ld64b, __arm_st64b, __arm_st64bv, __arm_st64bv0`, usually by compiling small wrappers and checking emitted instructions, feature macros, or expected diagnostics.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_ld64b`, `__arm_st64b`, `__arm_st64bv`, `__arm_st64bv0`. Top-level wrappers/helpers: `func1(const void * addr)`, `func2(void *addr, data512_t value)`, `func3(void *addr, data512_t value)`, `func4(void *addr, data512_t value)`.

## Control Flow
Execution is case-by-case through `func1`, `func2`, `func3`, `func4`; each function performs small setup, calls the target intrinsic or arithmetic idiom, and returns or stores the result for later inspection.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-options`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-options "-march=armv8-a+ls64 -O0" }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
