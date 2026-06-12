# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vminnmv_f16_1.c

## Purpose
- This file hand-writes a runtime reduction test for `vminnmv_f16`, `vminnmvq_f16`. The core objective is to prove that the scalar minimum result is independent of which lane holds the winning value.
- Unlike the template-based wrappers, this test explicitly permutes the source data so the minimum travels across each lane position.

## Important APIs/Data Structures
- FP16 constants are built with `FP16_C`, and expected scalar outputs are stored as raw `uint16_t` bit patterns in `expect`, `expect_alt`.
- Execution helpers observed: `VECT_VAR_DECL`, `DECL_VARIABLE`, `VLOAD` plus `abort`-based failure checks.
- Main entry points: `exec_vminnmv_f16`, `main`.

## Control Flow
- The `exec_*` function clears result state, loads a 4-lane FP16 vector, computes the reduction, then repeats with the same winning value moved across each lane position.
- It repeats the same idea for the 8-lane `q` form so both narrow and wide reductions are covered.
- Validation is done by reinterpreting the scalar FP16 result as `uint16_t` and calling `abort()` on any mismatch, which makes the oracle independent of printing or formatting helpers.

## Dependencies
- Direct includes: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`.
- Runtime gating and target options are carried by: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
- The file still relies on `arm-neon-ref.h` and `compute-ref-data.h` for vector declaration/load macros even though the final scalar comparison is manual.

## Integration Points
- Integrates directly with the AArch64 FP16 reduction builtins rather than through a shared `.inc` harness.
- This style complements template coverage by stressing reduction-order invariance, which templates based on a single buffer load do not naturally emphasize.

## Risks
- Coverage is intentionally narrow: only one set of candidate values is permuted, so other NaN/sign-zero corner cases are not explored unless baked into the chosen constants.
- Raw-bit comparison is accurate for FP16 semantics but assumes the expected encodings were transcribed correctly.
- Manual repetition across lane positions is verbose and easy to drift if the intrinsic family grows.

## Test/Build Signals
- This is a runtime test with an explicit `main` that calls the local `exec_*` helper.
- Failure is signaled via `abort()` rather than by `CHECK` macros.
- DejaGnu target directives present: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */` `/* { dg-add-options arm_v8_2a_fp16_neon } */` `/* { dg-skip-if "" { arm*-*-* } } */`
