# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslei-2.c

## Purpose
This file is the unsigned immediate compare variant for the LSX less-than-or-equal family. It verifies `__lsx_vslei_bu`, `__lsx_vslei_hu`, `__lsx_vslei_wu`, and `__lsx_vslei_du`.

## Important APIs/data structures
- `__m128i`: primary vector type.
- `__lsx_vslei_bu`, `__lsx_vslei_hu`, `__lsx_vslei_wu`, `__lsx_vslei_du`: unsigned immediate compare intrinsics under test.
- Unsigned immediate literals such as `0x1f`, `0x1d`, `0xe`, and similar values are placed directly in calls to probe encoding and comparison boundaries.
- `ASSERTEQ_64(__LINE__, expected, actual)`: validation hook.

## Control flow
`main` is another straight-line test driver. For each case it:
1. Writes an input vector and expected mask.
2. Calls one unsigned `vslei_*u` intrinsic with a literal immediate.
3. Asserts the output.

The file is arranged by element width, starting with many byte cases and then moving through halfword, word, and doubleword lanes.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- GCC test flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Complements `lsx-vslei-1.c` the same way unsigned `vsle` complements signed `vsle`.
- Helps catch backend mistakes where unsigned thresholds are compared as signed immediates or lanes are widened incorrectly.
- Uses the standard GCC LoongArch LSX runtime harness.

## Risks
- Unsigned immediate semantics are easy to mis-handle near encoding limits, but the file still checks only a sample of available immediate values.
- Expected masks are hand-authored and therefore susceptible to maintenance errors.
- As with the other generated LSX tests, there is no abstraction layer between vector setup and assertions.

## Test/build signals
- Runtime test using `-mlsx -w -fno-strict-aliasing`.
- Contains 39 `ASSERTEQ_64` checks.
- Covers unsigned immediate compare forms across all four lane widths.
- Passing means the compiler emitted correct unsigned immediate compare behavior for the sampled thresholds.
