# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmsknz.c

## Purpose
Checks `__lsx_vmsknz_b`, which emits a byte-lane nonzero mask. The test concentrates on sparse nonzero bytes, all-zero input, all-nonzero input, and mixed patterns containing `0x80`, packed halfword-like values, and replicated payloads.

## Important APIs/Data Structures
- `__lsx_vmsknz_b`: intrinsic under test.
- `__m128i`: holds the source vector and expected mask vector.
- `ASSERTEQ_64`: validates the produced mask.

## Control Flow
The file is a compact linear test program. For each case it writes a single source vector, hardcodes the expected mask bits in `__m128i_result`, calls `__lsx_vmsknz_b`, and asserts. Every case targets the byte interpretation specifically; there are no alternate width variants.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile flags from the `dg-options` comment

## Integration Points
This file extends the LSX mask test cluster with nonzero detection. It relies on the same shared harness and value-setup idiom used across the `vector/lsx` directory.

## Risks
- Coverage is limited to the byte form, so regressions in other hypothetical widths would need separate files.
- Expected masks are encoded in packed scalar form, which is compact but less self-describing than per-lane comments.

## Test/Build Signals
- Must compile with `-mlsx`.
- Assertions are the only runtime signal; a clean run exits normally.
