# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vinsgr2vr.c

## Purpose
This runtime testcase validates scalar-to-vector lane insertion intrinsics in the LSX API. It verifies that byte, halfword, word, and doubleword scalar values are inserted into the correct vector lane while leaving all other lanes unchanged.

## Important APIs/data structures
- `__lsx_vinsgr2vr_b`, `__lsx_vinsgr2vr_h`, `__lsx_vinsgr2vr_w`, `__lsx_vinsgr2vr_d`: insert scalar general-register values into a selected LSX vector lane.
- `__lsx_vpickve2gr_w`, `__lsx_vpickve2gr_wu`: incidental extraction helpers used in a couple of places.
- `__m128i`: vector type used for source vectors and expected modified vectors.
- Scalar temporaries `int_op1` and `long_op1`: provide insertion payloads.
- `ASSERTEQ_64(__LINE__, expected, actual)`: per-case output checker.

## Control flow
The file is a flat sequence of insertion checks. Each case seeds a starting vector, assigns a scalar payload, writes the expected post-insertion vector, calls one `vinsgr2vr` intrinsic with a literal lane index, and asserts exact equality. The coverage intentionally touches multiple lane positions, including boundary lanes such as the last byte lane and upper word/doubleword lanes.

## Dependencies
- `../simd_correctness_check.h` for assertions.
- `<lsxintrin.h>` for insertion intrinsic declarations and vector types.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file exercises a key bridge between scalar general-purpose registers and LSX vectors. In the GCC testsuite it validates backend lowering for insertion builtins, immediate lane handling, and preservation of untouched vector lanes.

## Risks
- The test assumes literal lane indices are encoded correctly; it does not separately verify diagnostic behavior for invalid indices.
- Scalar payload variables are larger than some target element widths, so the observed semantics depend on truncation rules that are only implicit in the expected constants.
- Because all cases are hand-authored, lane-order misunderstandings can be hard to detect without recomputing expected results manually.

## Test/build signals
- Runtime pass/fail comes from `ASSERTEQ_64`.
- Build success confirms the scalar-insertion builtin family is accepted for LSX.
- Variation across widths and lane numbers provides a strong signal for correct immediate encoding and selective lane overwrite behavior.
