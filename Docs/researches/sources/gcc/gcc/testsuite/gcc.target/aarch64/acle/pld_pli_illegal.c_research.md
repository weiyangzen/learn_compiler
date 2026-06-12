# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/acle/pld_pli_illegal.c

## Purpose
Exercises negative or feature-gating diagnostics around `__pldx, __plix`, ensuring GCC rejects unsupported ISA combinations, unavailable ACLE entry points, or invalid intrinsic forms.

## Important APIs/Data Structures
Primary intrinsic surface: `__pldx`, `__plix`. Top-level wrappers/helpers: `data_rw_prefetch_bad_bounds(void *a)`, `insn_prefetch_bad_bounds(void *a)`. Notable macro scaffolding: `KIND_LOW`, `KIND_HIGH`, `LEVEL_LOW`, `LEVEL_HIGH`, `POLICY_LOW`, `POLICY_HIGH`.

## Control Flow
Runtime flow is intentionally minimal: the translation unit reaches the guarded intrinsic or invalid usage quickly so compilation triggers the expected diagnostic before any meaningful execution path exists.

## Dependencies
Direct headers: `arm_acle.h`. Testsuite harness hooks: `dg-do`, `dg-error`.

## Integration Points
The file integrates with GCC’s AArch64 frontend/backend via ACLE headers, target-feature flags, and DejaGnu postconditions that inspect diagnostics or generated assembly. Macro naming and expansion rules are part of the integration surface wherever concrete function or vector-type families are synthesized from preprocessor parameters.

## Risks
Negative coverage depends on stable diagnostic timing and wording; moving a gate between parser, semantic analysis, and expansion can invalidate the expected failure mode.

## Test/Build Signals
DejaGnu signals: `{ dg-do compile }`; `{ dg-error {argument 1 must be a constant immediate in range \[0,1\]} }`; `{ dg-error {argument 2 must be a constant immediate in range \[0,3\]} }`; `{ dg-error {argument 3 must be a constant immediate in range \[0,1\]} }`; `{ dg-error {argument 1 must be a constant immediate in range \[0,3\]} }`; `{ dg-error {argument 2 must be a constant immediate in range \[0,1\]} }`. The main build signal is successful compilation plus any follow-up directive-based scans for diagnostics or assembler text.
