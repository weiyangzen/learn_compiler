# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcvth.c

## Purpose
This file verifies the LASX “high-half” and “low-half” floating-point conversion intrinsics. It checks that extracting and widening selected halves of packed vectors produces the expected float or double bit patterns for `__lasx_xvfcvth_d_s`, `__lasx_xvfcvth_s_h`, `__lasx_xvfcvtl_d_s`, and `__lasx_xvfcvtl_s_h`.

## Important APIs/data structures
- `__lasx_xvfcvth_d_s(__m256)`: converts the high single-precision lanes to double-precision lanes.
- `__lasx_xvfcvth_s_h(__m256i)`: converts the high half-precision lanes to single-precision lanes.
- `__lasx_xvfcvtl_d_s(__m256)`: converts the low single-precision lanes to double-precision lanes.
- `__lasx_xvfcvtl_s_h(__m256i)`: converts the low half-precision lanes to single-precision lanes.
- `__m256i`, `__m256`, `__m256d`: reused as raw storage and typed vector views.
- `ASSERTEQ_64` and `ASSERTEQ_32`: lane-wise exact comparison helpers.

## Control flow
`main` is organized in four large linear phases, one per intrinsic family. Early cases validate `xvfcvth_d_s`, then `xvfcvth_s_h`, then the matching low-half forms `xvfcvtl_d_s` and `xvfcvtl_s_h`. Within each phase, each case writes raw lane data, prepares an expected result vector, performs the conversion, and asserts exact equality. The test repeatedly uses zero vectors as control cases and interleaves them with patterned inputs that reveal whether the intrinsic selected the intended half of the source vector.

## Dependencies
- `../simd_correctness_check.h` for result validation.
- `<lasxintrin.h>` for vector types and intrinsic declarations.
- DejaGnu option line `-mlasx -w -fno-strict-aliasing`, needed for LASX codegen and for the aggressive pointer-based initialization style.

## Integration points
This file is tightly integrated with the LoongArch LASX backend because it checks both data conversion and lane-selection semantics. It also depends on the shared testsuite convention that vector values are loaded through aliasing stores and compared through raw-bit assertions. Sibling LASX conversion tests can use it as the half-select counterpart to broader conversion coverage in `lasx-xvfcvt.c`.

## Risks
- The test conflates conversion correctness and lane-selection correctness. A failure does not immediately tell whether the bug is in widening, high/low extraction, or lane ordering.
- Exact expected bit patterns make the file sensitive to rounding-mode assumptions and subnormal handling.
- The pointer-punned initialization is only safe because the file explicitly disables strict aliasing.
- Like many generated-style tests, it contains unused template locals that add noise to manual review.

## Test/build signals
- Build signal: requires a compiler and target configuration that accepts `-mlasx` and exposes LASX intrinsics.
- Runtime signal: each intrinsic family has multiple independent `ASSERTEQ` checkpoints, so failures localize to a specific phase of high/low conversion.
- Behavioral signal: the mix of zero, signed, repeated, and small-magnitude patterns is designed to catch both lane-pick mistakes and representational widening errors.
