# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmlXh_lane.inc

## Purpose
- This file is a reusable testsuite template for shared rounded saturating doubling lane harness.
- It does not stand alone; wrapper sources inject intrinsic names, expected arrays, and feature flags before including `vqrdmlXh_lane.inc`.

## Important APIs/Data Structures
- Macro entry points: `TEST_VQRDMLXH_LANE2`, `TEST_VQRDMLXH_LANE1`, `TEST_VQRDMLXH_LANE`, `TEST_MSG_MUL`, `TEST_MSG_ROUND`.
- Harness macros used inside the template: `DECL_VARIABLE`, `VLOAD`, `VDUP`, `CHECK`, `Set_Neon_Cumulative_Sat`.
- The template expects wrapper-provided symbols such as `INSN_NAME`/`INSN`, `TEST_MSG`, and expected result tables like `expected`, `expected_mul`, `expected_round`.

## Control Flow
- The template emits an `exec_*` function and a small `main` wrapper.
- Typical flow is: declare vectors, clear result buffers with `clean_results`, load baseline data with `VLOAD`, synthesize secondary operands with `VDUP`, run the intrinsic through a `TEST_*` macro, store with `vst1*`, then compare against wrapper-owned expected arrays via `CHECK*` macros.
- Templates that call `Set_Neon_Cumulative_Sat` add explicit saturation or rounding phases beyond the nominal path.

## Dependencies
- This fragment depends on the includer to pull in headers and reference helpers; within the listed subset the observable coupling is through macros and expected tables, not through standalone functions.
- Included support visible from the emitted code path is based on macros like `DECL_VARIABLE`, `VLOAD`, `VDUP`, `CHECK`, `Set_Neon_Cumulative_Sat` rather than direct local includes.

## Integration Points
- Listed includers in this work item: `sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmlah_lane.c`, `sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrdmlsh_lane.c`.
- The template is part of the GCC AArch64 AdvSIMD testsuite style where many intrinsics share one execution skeleton and differ only in expected data and selected intrinsic macro names.

## Risks
- Macro-driven templates are brittle if wrapper files define inconsistent element widths, expected array ordering, or lane constants.
- Because the same text expands into multiple tests, a template bug can systematically invalidate an entire intrinsic family.
- Readability is low: control flow is spread across the includer and this fragment, which raises maintenance cost when adding new variants.

## Test/Build Signals
- The template itself is a runtime harness: it emits `main`, writes results with `vst1*`, and validates with `CHECK`, `CHECK_FP`, or related helpers.
- Build gating normally lives in wrapper `.c` files rather than the template body, so target restrictions must be read from includers.
