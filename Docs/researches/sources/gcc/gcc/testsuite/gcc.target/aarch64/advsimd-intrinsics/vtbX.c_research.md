# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vtbX.c

## Purpose
This file validates the table lookup and table extension AdvSIMD intrinsics `vtbl1..4` and `vtbx1..4`. It checks both pure lookup behavior and the default-value fallback behavior when indices are outside the table span.

## Important APIs/Data Structures
Key assets are the `expected_vtbl*` and `expected_vtbx*` arrays, the `exec_vtbX` driver, lookup-table storage, and macro families `TEST_VTBL1`, `TEST_VTBLX`, `TEST_VTBX1`, and `TEST_VTBXX`. Data structures are primarily 8-bit vector forms across signed, unsigned, polynomial, and optional MFLOAT8 types. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`. Locally visible functions: `exec_vtbX`; `main`. Key macros: `DECL_VTBX`; `TEST_VTBL1`; `TEST_VTBLX`; `DECL_ALL_VTBLX`; `TEST_ALL_VTBL1`; `TEST_ALL_VTBLX`; `TEST_MSG`; `TEST_VTBX1`; `TEST_VTBXX`; `TEST_ALL_VTBX1`.

## Control Flow
`main` calls `exec_vtbX`, which builds a 32-byte lookup table, seeds index vectors with both in-range and out-of-range values, runs each VTBL and VTBX family, clears shared result storage between phases, and validates the observed vectors against the baked expectations.

## Dependencies
Dependencies are `<arm_neon.h>` and the local harness headers `arm-neon-ref.h` and `compute-ref-data.h`. This source is self-contained for expected values and does not rely on another `.inc` file for the control logic. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`.

## Integration Points
The file plugs into the directory's common result-checking helpers and exercises GCC's mapping of table intrinsics onto AArch64 AdvSIMD instructions. The default-vector path in VTBX also checks that inactive lanes are preserved correctly.

## Risks
Because expectations are manually enumerated, any mismatch in index construction, lookup-table initialization, or type-specific formatting can fail the test independently of code generation. Optional MFLOAT8 coverage also makes target configuration matter.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
