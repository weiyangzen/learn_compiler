# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vffint-3.c

## Purpose
This file tests unsigned integer-to-floating LSX conversions. It verifies conversion of unsigned 64-bit integers to doubles and unsigned 32-bit integers to floats, covering zero, small positives, maximum unsigned values, and mixed-lane patterns.

## Important APIs/data structures
- `__lsx_vffint_d_lu` converts unsigned 64-bit integer lanes to doubles.
- `__lsx_vffint_s_wu` converts unsigned 32-bit integer lanes to floats.
- `__m128i` stores integer inputs, `__m128d` stores double results, `__m128` stores float results.
- `ASSERTEQ_64` and `ASSERTEQ_32` validate the returned vectors.

## Control flow
The file starts with `__lsx_vffint_d_lu` cases and then moves to `__lsx_vffint_s_wu`. Each case fully initializes the source vector and expected floating result, calls the intrinsic once, and performs an immediate assertion. The pattern isolates unsigned semantics, especially around all-ones inputs where signed and unsigned conversions would differ sharply.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- `-mlsx -w -fno-strict-aliasing`

## Integration points
This source belongs to GCC's LSX conversion tests and complements the signed coverage in `lsx-vffint-2.c`. It gives a direct signal that unsigned conversion intrinsics are declared correctly and lowered to the unsigned forms rather than reusing signed behavior.

## Risks
- The file is short, so it provides focused but not exhaustive unsigned coverage.
- Maximum-value expectations are encoded directly as IEEE bit patterns, which are easy to mistype.
- Since signed and unsigned forms are split across files, a maintainer has to compare multiple reports or sources to see the full conversion matrix.

## Test/build signals
- Successful execution confirms correct unsigned widening to double and unsigned conversion to float.
- A failure would strongly suggest signed/unsigned confusion, incorrect range handling, or result-lane mispacking.
- Build success confirms unsigned LSX conversion intrinsics are wired into the target headers and backend.
