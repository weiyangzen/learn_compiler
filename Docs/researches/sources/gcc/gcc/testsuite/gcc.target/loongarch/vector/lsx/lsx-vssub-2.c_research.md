# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vssub-2.c

## Purpose
This companion file covers the unsigned saturating subtraction variants for LSX. It verifies underflow-to-zero behavior for byte, halfword, word, and doubleword unsigned element types.

## Important APIs/Data Structures
The file uses `__m128i` vectors and `ASSERTEQ_64`. The relevant intrinsics are `__lsx_vssub_bu`, `__lsx_vssub_hu`, `__lsx_vssub_wu`, and `__lsx_vssub_du`; one `__lsx_vpickve2gr_b` call extracts a scalar lane as an auxiliary check.

## Control Flow
`main` executes a series of independent test records. Every record writes operand vectors, computes one unsigned saturating subtraction, and validates the produced vector against a precomputed reference.

## Dependencies
The direct dependencies are `<lsxintrin.h>` and `../simd_correctness_check.h`. The file is compiled under `-mlsx -w -fno-strict-aliasing`, matching the aliasing pattern used for literal vector construction.

## Integration Points
This test plugs into GCC's LoongArch target testsuite as a regression guard on unsigned saturating arithmetic expansion. The multiple widths ensure that separate backend patterns for `bu`, `hu`, `wu`, and `du` all stay correct.

## Risks
Unsigned saturation bugs often appear only around boundary values, so the test's usefulness depends on the quality of its chosen literals. Like the other LSX intrinsic tests, it depends on vector memory layout and on the harness actually executing `main`.

## Test/Build Signals
The build signal is the LSX-enabled compile. The runtime signal is the absence of assertion failures while `main` walks all cases and returns successfully.
