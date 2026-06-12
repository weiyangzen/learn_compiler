# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcvt-2.c

## Purpose
This source tests LSX narrowing floating-point conversions in both directions present here: packing single-precision floats down to half-precision representations and converting double-precision inputs down to single-precision results. The file checks both value conversion and the way two input vectors are combined into one result vector.

## Important APIs/data structures
- `__lsx_vfcvt_h_s` narrows pairs of single-precision vectors into packed half-precision bit patterns returned in `__m128i`.
- `__lsx_vfcvt_s_d` narrows pairs of double-precision vectors into a `__m128` result.
- `__m128`, `__m128d`, and `__m128i` are the core operand/result types.
- `ASSERTEQ_64` validates packed half outputs, and `ASSERTEQ_32` validates single-precision outputs.

## Control flow
The file is structured as a sequence of explicit conversion scenarios. Each scenario initializes two source vectors, writes the expected packed result, calls the narrowing intrinsic, and asserts. The early portion focuses on `__lsx_vfcvt_h_s`, while later cases cover `__lsx_vfcvt_s_d`, including zeros, infinities, and large integer-like encodings.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- GCC testsuite flags `-mlsx -w -fno-strict-aliasing`

## Integration points
This file participates in GCC's LSX runtime conversion coverage and helps ensure that narrowing convert intrinsics preserve lane ordering, source selection across the two inputs, and the expected floating encoding in the result.

## Risks
- Packed half-precision expectations are opaque because they are checked as integer bitfields.
- Two-source conversion APIs are more error-prone than single-source forms because lane placement bugs can masquerade as numeric conversion bugs.
- The test is representative rather than exhaustive for overflow, underflow, and rounding behavior.

## Test/build signals
- A passing run shows both narrowing APIs produce the exact expected packed outputs.
- Failures can indicate numeric conversion problems, wrong source-lane interleaving, or incorrect result packing.
- Successful compilation confirms GCC's LSX header exposes these narrowing conversion intrinsics in this target mode.
