# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vftint-3.c

## Purpose
This LSX runtime testcase validates floating-point-to-integer conversion intrinsics for signed 32-bit results. It focuses on both single-precision and double-precision inputs and exercises the default conversion form plus the explicit rounding-mode variants to make sure GCC lowers each intrinsic to the expected LSX operation and preserves edge-case behavior.

## Important APIs/data structures
- `__lsx_vftint_w_s`, `__lsx_vftint_w_d`: convert packed `float`/`double` lanes to signed 32-bit integer lanes.
- `__lsx_vftintrz_*`, `__lsx_vftintrm_*`, `__lsx_vftintrp_*`, `__lsx_vftintrne_*`: conversion variants with round toward zero, minus infinity, plus infinity, and nearest-even semantics.
- `__m128`, `__m128d`, `__m128i`: 128-bit vector containers used as raw lane storage for inputs and expected outputs.
- `ASSERTEQ_64(__LINE__, expected, actual)`: helper from `simd_correctness_check.h` that compares 128-bit outputs lane-wise and reports the originating line on failure.

## Control flow
`main` is a linear sequence of test vectors. Each case manually writes bit patterns into vector operands through aliased scalar pointers, initializes an expected `__m128i_result`, calls one LSX intrinsic, and immediately checks the result with `ASSERTEQ_64`. There is no branching beyond what the assertion helper may do internally. The file intentionally mixes ordinary values with zeros, all-ones bit patterns, NaN-like encodings, saturating cases, and sign-boundary cases.

## Dependencies
- `../simd_correctness_check.h` for the assertion macro and test harness conventions.
- `<lsxintrin.h>` for LSX intrinsic declarations and vector typedefs.
- DejaGNU directives via `/* { dg-options "-mlsx -w -fno-strict-aliasing" } */`, which require LSX code generation, suppress warnings, and avoid strict-aliasing complaints caused by the test’s raw bit reinterpretation pattern.

## Integration points
This file integrates with the GCC testsuite runtime harness for LoongArch LSX targets. It is one member of a broader intrinsic-validation suite that uses the same harness style and naming convention, so failures here help isolate regressions in GCC builtin expansion, instruction selection, or LSX runtime semantics for signed float-to-int conversions.

## Risks
- The test depends on pointer punning into vector objects; without `-fno-strict-aliasing`, the setup code would be more fragile.
- Expected values are embedded as raw constants, so understanding intent requires knowing LSX conversion rules and IEEE-754 encodings.
- Coverage is broad but still sample-based; a compiler bug affecting untested lane patterns or optimization contexts could escape.

## Test/build signals
- This is a runtime test, not a compile-only scan.
- Successful execution means every `ASSERTEQ_64` comparison passed.
- The build signal is simply that the file compiles under `-mlsx`; the stronger signal is runtime agreement across the default and four explicit rounding-mode conversion families.
