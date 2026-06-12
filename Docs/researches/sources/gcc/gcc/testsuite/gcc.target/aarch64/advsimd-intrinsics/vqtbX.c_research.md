# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqtbX.c

## Purpose
Exercises the table lookup and table extension intrinsics `vqtbl1/2/3/4*` and `vqtbx1/2/3/4*`, including both 64-bit and 128-bit destination forms and `int8`, `uint8`, and `poly8` element types. The file is designed to verify correct in-range lookup behavior and correct fallback behavior for out-of-range indices.

## Important APIs/data structures
- Large families of `expected_vqtbl*`, `expected_vqtbx*`, and `...q` arrays define golden outputs for every lookup/extension variant and data type family.
- `lookup_table[4*16]` is the backing byte table, filled with a simple linear pattern `i - 15`.
- Macros such as `TEST_VQTBL1`, `TEST_VQTBLX`, `TEST_VQTBX1`, and `TEST_VQTBXX` abstract the distinct calling conventions of single-table and multi-table intrinsics.
- `default_vector` is only used by `vqtbx*` forms to supply the preserved value for out-of-range indices.

## Control flow
1. `exec_vqtbX` declares byte vectors, table-vector arrays, result vectors, and default vectors for all required type families.
2. It populates the lookup table with a deterministic byte ramp and constructs index vectors that include both in-range and deliberately out-of-range entries.
3. It runs `vqtbl1`, then `vqtbl2/3/4`, checking 64-bit and 128-bit destination outputs against the corresponding expected arrays.
4. It initializes `default_vector` and repeats the process for `vqtbx1` and `vqtbx2/3/4`, verifying that out-of-range lanes keep the default value instead of zero.
5. `main` calls `exec_vqtbX`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.
- A `dg-skip-if` directive excludes Arm 32-bit targets.

## Integration points
- This file touches several distinct AdvSIMD API shapes: single-vector table inputs, array-of-vectors table inputs, plain lookup, and default-preserving extension lookup.
- It also validates GCC handling of `poly8` overloads, which are often less exercised than signed and unsigned byte forms.

## Risks
- The test is byte-layout sensitive and therefore tightly coupled to the exact lane order used by Neon loads and stores.
- Because many variants share the same index pattern, a bug specific to another index layout could escape.
- The macro-heavy structure makes it easy to overlook the calling-convention differences between `vqtbl1`/`vqtbx1` and the multi-table forms.

## Test/build signals
- `/* { dg-skip-if "" { arm*-*-* } } */` marks the file as AArch64-only.
- Passing requires exact `CHECK` and `CHECK_POLY` matches for all `vqtbl*` and `vqtbx*` families, with different expectations for out-of-range lanes.
