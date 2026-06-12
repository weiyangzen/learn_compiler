# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmax-2.c

## Purpose
This file is the unsigned counterpart to `lsx-vmax-1.c`. It verifies LSX unsigned per-lane maximum behavior for byte, halfword, word, and doubleword widths. It contains 38 checks across 361 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmax_bu`
- `__lsx_vmax_hu`
- `__lsx_vmax_wu`
- `__lsx_vmax_du`
- `ASSERTEQ_64`

The `_u` suffixed forms are the main distinction from the signed file and are essential because max results differ materially when high-bit-set lanes are interpreted as unsigned.

## Control Flow
The structure is identical to the other LSX tests: initialize raw vector constants, invoke one intrinsic, compare exact output. The file is grouped by width from bytes through doublewords. Many cases are chosen to distinguish signed and unsigned ordering, for example lanes with `0xff`, `0x8000`, or `0xffffffff` style patterns.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu compile options `-mlsx -w -fno-strict-aliasing`

## Integration Points
This source integrates with unsigned comparison lowering in the LoongArch LSX backend. It is especially useful as a complement to the signed max file because the same raw bit patterns should often produce different selected lanes under unsigned interpretation.

## Risks
- The test relies on readers understanding unsigned lane interpretation from intrinsic naming rather than local comments.
- It validates only a finite set of constants.
- The repeated raw writes into vector storage remain implementation-sensitive test code.

## Test/Build Signals
- Good compile signal for availability of unsigned max intrinsics at all widths.
- Good runtime signal for unsigned compare semantics, especially around all-ones and high-bit-set values.
- Comparative signal: together with `lsx-vmax-1.c`, this file can isolate signedness regressions in the backend.
