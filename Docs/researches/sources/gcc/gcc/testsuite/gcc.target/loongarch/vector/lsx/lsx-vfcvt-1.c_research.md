# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcvt-1.c

## Purpose
This test validates LSX widening floating-point conversion instructions that convert halfword-packed integer values to single-precision floats and single-precision floats to double-precision floats, using both high-half and low-half extraction forms. It ensures the compiler lowers each widening conversion variant correctly and preserves lane selection.

## Important APIs/data structures
- `__lsx_vfcvth_s_h` and `__lsx_vfcvtl_s_h` convert selected halfword lanes into single-precision floats.
- `__lsx_vfcvth_d_s` and `__lsx_vfcvtl_d_s` convert selected single-precision lanes into doubles.
- `__m128i` supplies the integer source bits for halfword conversions, while `__m128` and `__m128d` hold floating results.
- `ASSERTEQ_32` and `ASSERTEQ_64` validate float and double vectors respectively.

## Control flow
`main` alternates between preparing integer or float source vectors, preparing the expected widened floating result, invoking one conversion intrinsic, and asserting. Cases are grouped by intrinsic family, with repeated zero cases and mixed sign/value patterns used to confirm both lane extraction and numeric conversion behavior.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
The file serves as a runtime contract test for LSX conversion intrinsics in GCC's LoongArch testsuite. It verifies both frontend intrinsic declarations and backend code generation for widening convert-high and convert-low operations.

## Risks
- Expected floating outputs are encoded as raw IEEE bit patterns, which is precise but difficult to read.
- The file tests representative values but not all rounding or exceptional cases.
- High-half and low-half behavior is easy to mix up; the test's value is tied to the correctness of those expected lane selections.

## Test/build signals
- Passing indicates correct numerical widening and correct lane-half selection for all four intrinsics.
- Assertion failures can distinguish 32-bit result mismatches from 64-bit result mismatches through the macro used.
- Build success confirms the LSX conversion intrinsic family is available for the target configuration.
