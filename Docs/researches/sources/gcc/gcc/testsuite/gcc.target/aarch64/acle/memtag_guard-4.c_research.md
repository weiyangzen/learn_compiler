# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/memtag_guard-4.c

## Purpose
Exercises negative or feature-gating diagnostics around `__arm_mte_set_tag`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_mte_set_tag`. Top-level wrappers/helpers: `foo(int * p)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists. Pragma-scoped target changes locally enable or disable architectural features for only part of the file, then restore the previous option state.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-additional-options`, `dg-error`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-additional-options "-march=armv8.5-a+memtag" }`; `{ dg-error {ACLE function '__arm_mte_set_tag' requires ISA extension 'memtag'} }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
