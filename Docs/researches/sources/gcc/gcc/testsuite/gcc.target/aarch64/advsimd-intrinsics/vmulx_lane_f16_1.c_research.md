# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmulx_lane_f16_1.c

## Purpose
- This file is a hand-written FP16 runtime test for `vmulx_lane_f16`, `vmulxq_lane_f16`, `vmulx_laneq_f16`, `vmulxq_laneq_f16` with exact half-precision oracles rather than generic template data. It explicitly walks lane and/or laneq selectors with separate expected tables.
- The custom style is used because the file needs explicit expected tables for each lane choice or special-value case, which is more detailed than the shared wrappers usually carry.

## Important APIs/Data Structures
- Expected tables visible in the file: `expected0_static`, `expected1_static`, `expected2_static`, `expected3_static`, `expected_laneq0_static`, `expected_laneq1_static`, `expected_laneq2_static`, `expected_laneq3_static`, ....
- Harness helpers in use: `VECT_VAR_DECL`, `DECL_VARIABLE`, `VLOAD`, `CHECK`, `CHECK_FP`.
- Source operands are encoded with `FP16_C` and often split into named constants so special values and lane-specific expectations remain readable.

## Control Flow
- The local `exec_*` function loads explicit FP16 vectors, executes one or more intrinsic forms, stores results, and checks them phase by phase.
- For lane-oriented files, each lane selection is exercised separately instead of being abstracted behind a single template macro.
- Validation is done either with `CHECK_FP` against vector tables or with raw `abort()` checks for scalar-returning helpers.

## Dependencies
- Direct includes: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`.
- DejaGnu target directives and options: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
- The file uses the shared reference macros from `arm-neon-ref.h` and `compute-ref-data.h`, but the sequencing logic is local rather than delegated to a shared `.inc` file.

## Integration Points
- Integrates directly with the specialized FP16 AdvSIMD intrinsics that need custom expected tables or explicit lane enumeration.
- These tests complement the macro-based family wrappers by making unusual semantics such as `vmulx` special-value behavior visible in one source file.

## Risks
- Manual expected tables are verbose and easy to desynchronize from the intended intrinsic semantics.
- Coverage is only as broad as the enumerated lane cases and constants; there is no automatic cross-product generation.
- FP16 hardware gating means failures may only be observable on targets with the relevant scalar or vector extension enabled.

## Test/Build Signals
- Runtime checking uses an explicit `main`/`exec_*` path and either `CHECK_FP` or `abort()` as the oracle.
- Build gating is expressed through the file-local directives: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
