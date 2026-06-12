# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vqrshrn_n.c

## Purpose
Validates `vqrshrn_n*`, the rounded saturating shift-right narrow intrinsics without the “high-half preserve” operand. It covers signed and unsigned narrowing from 16/32/64-bit lanes down to 8/16/32-bit lanes.

## Important APIs/data structures
- `vector` holds the wide input lanes and `vector_res` the narrowed result.
- `TEST_VQRSHRN_N*` expands to the relevant intrinsic calls and clears cumulative saturation before each invocation.
- `expected`, `expected_sh3`, and `expected_shmax` encode nominal, moderately saturating, and maximal-shift behaviors.

## Control flow
1. `exec_vqrshrn_n` declares wide source vectors and narrow result vectors for both signed and unsigned data.
2. It loads baseline inputs from the harness buffer, uses arbitrary shift values, and checks `expected`.
3. It duplicates all-maximum values into the source vectors, reruns with shift `3`, and checks `expected_sh3`.
4. It reruns with width-sized shift counts (`8`, `16`, `32`) and checks `expected_shmax`.
5. `main` invokes `exec_vqrshrn_n`.

## Dependencies
- `<arm_neon.h>`.
- `arm-neon-ref.h` and `compute-ref-data.h`.
- The file is otherwise self-contained and does not include a template `.inc`.

## Integration points
- Provides the plain narrowing counterpart to `vqrshrn_high_n.c`.
- Uses the shared cumulative-saturation reset pattern, so it tests not just the numerical result but also the architectural saturating behavior expected by the harness.

## Risks
- Hard-coded expected vectors can become tedious to update if upstream harness buffer contents are changed.
- Only immediate shift counts are covered; variable-shift narrowing is outside this file’s scope.
- A harness bug in saturation handling could influence interpretation of failures.

## Test/build signals
- No `dg-*` directives are present here.
- The file passes only if all signed and unsigned narrowing variants produce the exact stored bit patterns for the three shift scenarios.
