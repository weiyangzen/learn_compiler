# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vffint-2.c

## Purpose
This source validates several LSX integer-to-floating conversion families: signed 64-bit integers to doubles, signed 32-bit integers to floats, and paired 64-bit integer inputs to float outputs. It is effectively a mixed signed-conversion coverage file for multiple destination widths.

## Important APIs/data structures
- `__lsx_vffint_d_l` converts signed 64-bit integer lanes to double-precision lanes.
- `__lsx_vffint_s_w` converts signed 32-bit integer lanes to single-precision lanes.
- `__lsx_vffint_s_l` converts signed 64-bit integer lanes from two input vectors into single-precision outputs.
- `__m128i`, `__m128`, and `__m128d` are the core data carriers, with `ASSERTEQ_32` and `ASSERTEQ_64` used according to result width.

## Control flow
The function is partitioned by intrinsic family. It first checks `__lsx_vffint_d_l`, then `__lsx_vffint_s_w`, and then the two-source `__lsx_vffint_s_l` cases. Each block is prepared by storing raw integer patterns into input vectors, storing expected floating encodings, invoking the intrinsic, and asserting immediately.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile settings `-mlsx -w -fno-strict-aliasing`

## Integration points
This file gives GCC's LoongArch backend a concentrated runtime check for signed integer-to-float conversions across multiple widths and API shapes. It verifies both data-width semantics and how multi-input conversion forms compose their result lanes.

## Risks
- Because the file mixes three intrinsic families, diagnosing failures requires attention to where in the linear test stream the failure occurred.
- Large signed integers near float precision limits can be hard to audit from their raw expected encodings.
- Two-input forms add lane-placement risk beyond pure numeric conversion correctness.

## Test/build signals
- Passing indicates correct signed conversion semantics for 32-bit and 64-bit integers into float and double outputs.
- Failures can reveal sign handling mistakes, precision-limit bugs, or incorrect lane sourcing for `__lsx_vffint_s_l`.
- The use of both 32-bit and 64-bit assert macros helps isolate the failing conversion family quickly.
