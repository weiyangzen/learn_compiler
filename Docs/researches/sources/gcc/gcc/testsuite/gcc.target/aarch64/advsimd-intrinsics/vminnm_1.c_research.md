# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vminnm_1.c

## Purpose
- This source is a thin wrapper around the shared template `binary_op_float.inc`. Its main role is to bind expected result tables and test metadata to the intrinsic family named by `vminnm`.
- The wrapper is therefore mostly declarative: it describes what to test, while the included template supplies the execution loop.

## Important APIs/Data Structures
- Key file-local configuration symbols: `vminnm`, `HAS_FLOAT16_VARIANT`, `expected`, `expected_nan`, `expected_mnan`, `expected_inf`, `expected_minf`, `expected_zero1`, ....
- Included template: `binary_op_float.inc` (included but outside this work item).
- Expected result coverage visible in this wrapper spans `hfloat16x4`, `hfloat16x8`.

## Control Flow
- Local control flow stops after data and macro definitions; the real `exec_*` function and `main` are expected to come from the included template.
- The wrapper contributes ordering-sensitive expected arrays, optional feature flags, and a printable `TEST_MSG` string consumed by the template.
- Extra arrays such as NaN, infinity, saturation, or rounding oracles indicate that the template will execute multiple semantic subcases rather than only a nominal path.

## Dependencies
- Direct includes observed: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`, `binary_op_float.inc`.
- File-local target directives: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */`
- The actual execution skeleton is delegated to `binary_op_float.inc`, so some behavior is only inferable from this wrapper unless the template is also in the listed subset.

## Integration Points
- Integrates the GCC testsuite data/oracle layer with a reusable AdvSIMD execution harness.
- This file is also the place where feature gating is refined for a specific intrinsic family, for example by enabling FP16-only variants or by reducing width coverage.

## Risks
- Expected-table order must exactly match the template traversal order; a silent mismatch can make failures hard to diagnose.
- When the template lives outside the inspected subset, maintainers must reason about behavior across an implicit include boundary.
- Wrapper files can look simple while still carrying most of the semantic burden through their expected arrays.

## Test/Build Signals
- Although the file body is declarative, the included template turns it into a runtime testsuite entry with result comparisons.
- The strongest build/test gates visible directly in this wrapper are: `/* { dg-require-effective-target arm_v8_2a_fp16_neon_hw } */`
