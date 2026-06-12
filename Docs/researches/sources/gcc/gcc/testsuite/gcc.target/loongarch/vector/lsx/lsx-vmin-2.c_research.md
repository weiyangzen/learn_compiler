# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmin-2.c

## Purpose
This file verifies unsigned LSX vector minimum intrinsics for byte, halfword, word, and doubleword lanes. It complements `lsx-vmin-1.c` by checking that the compiler performs unsigned lane comparisons when selecting minima. The file has 36 assertions across 343 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmin_bu`
- `__lsx_vmin_hu`
- `__lsx_vmin_wu`
- `__lsx_vmin_du`
- `ASSERTEQ_64`

Unsigned semantics matter most for lanes with the top bit set, which appear throughout the constants in this source.

## Control Flow
The control flow is the same repeated pattern used throughout the LSX tests:
1. write exact lane patterns into `op0`, `op1`, and `result`,
2. invoke one unsigned min intrinsic,
3. assert equality.

The file walks width-by-width from bytes to doublewords. Many cases compare zeros against large unsigned-looking values, all-ones against smaller constants, and identical vectors against themselves.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `dg-options` enabling LSX and disabling strict aliasing assumptions

## Integration Points
This file exercises unsigned compare-and-select lowering in the LoongArch LSX backend. It also provides a counterpart to the signed min file, which is useful when triaging whether a backend regression is in signedness handling or the underlying min instruction selection.

## Risks
- The file's meaning depends on knowledge of the `_u` suffixed intrinsic names.
- It samples many useful cases but still does not prove full unsigned min semantics.
- Raw memory writes into vector storage are deliberate testsuite practice but not portable application-style code.

## Test/Build Signals
- Compilation validates the unsigned min intrinsics are exposed by the LSX header.
- Execution validates lane-wise unsigned minima on representative constants.
- In combination with `lsx-vmin-1.c`, this file provides a solid signal for signedness-specific regressions.
