# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/memtag_2a.c

## Purpose
Exercises negative or feature-gating diagnostics around `__arm_mte_get_tag, __arm_mte_create_random_tag, __arm_mte_increment_tag, __arm_mte_ptrdiff, ...`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `__arm_mte_get_tag`, `__arm_mte_create_random_tag`, `__arm_mte_increment_tag`, `__arm_mte_ptrdiff`, `__arm_mte_exclude_tag`, `__arm_mte_set_tag`. Top-level wrappers/helpers: `test_memtag_warning_return_qualifier(void)`, `test_memtag_warning_argument(void)`, `test_memtag_error_argument(void)`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-require-effective-target`, `dg-options`, `dg-warning`, `dg-error`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode. These tests are tightly coupled to exact architectural feature gating, so regressions may appear either as wrong code generation or as missing/incorrect predefined feature macros.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-require-effective-target lp64 }`; `{ dg-options "-O3 -march=armv8.5-a+memtag" }`; `{ dg-warning {assignment} }`; `{ dg-error {assignment} }`; `{ dg-error {} }`; `{ dg-error {argument} }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text. Effective-target requirements mean the harness will skip the test when ABI or ISA prerequisites are unavailable.
