# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vmin.c

## Purpose
- This source is a thin wrapper around the shared template `binary_op_no64.inc`. Its main role is to bind expected result tables and test metadata to the intrinsic family named by `vmin`.
- The wrapper is therefore mostly declarative: it describes what to test, while the included template supplies the execution loop.

## Important APIs/Data Structures
- Key file-local configuration symbols: `vmin`, `HAS_FLOAT_VARIANT`, `HAS_FLOAT16_VARIANT`, `expected`, `expected_nan`, `expected_mnan`, `expected_inf`, `expected_minf`, ....
- Included template: `binary_op_no64.inc` (included but outside this work item).
- Expected result coverage visible in this wrapper spans `int8x8`, `int16x4`, `int32x2`, `uint8x8`, `uint16x4`, `uint32x2`, `hfloat16x4`, `hfloat32x2`, ....

## Control Flow
- Local control flow stops after data and macro definitions; the real `exec_*` function and `main` are expected to come from the included template.
- The wrapper contributes ordering-sensitive expected arrays, optional feature flags, and a printable `TEST_MSG` string consumed by the template.
- Extra arrays such as NaN, infinity, saturation, or rounding oracles indicate that the template will execute multiple semantic subcases rather than only a nominal path.

## Dependencies
- Direct includes observed: `arm_neon.h`, `arm-neon-ref.h`, `compute-ref-data.h`, `binary_op_no64.inc`.
- File-local target directives: No `dg-*` directives appear in the file body.
- The actual execution skeleton is delegated to `binary_op_no64.inc`, so some behavior is only inferable from this wrapper unless the template is also in the listed subset.

## Integration Points
- Integrates the GCC testsuite data/oracle layer with a reusable AdvSIMD execution harness.
- This file is also the place where feature gating is refined for a specific intrinsic family, for example by enabling FP16-only variants or by reducing width coverage.

## Risks
- Expected-table order must exactly match the template traversal order; a silent mismatch can make failures hard to diagnose.
- When the template lives outside the inspected subset, maintainers must reason about behavior across an implicit include boundary.
- Wrapper files can look simple while still carrying most of the semantic burden through their expected arrays.

## Test/Build Signals
- Although the file body is declarative, the included template turns it into a runtime testsuite entry with result comparisons.
- The strongest build/test gates visible directly in this wrapper are: No `dg-*` directives appear in the file body.
