# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vflogb_s.c

## Purpose
This file tests the single-precision LSX vector `logb` intrinsic `__lsx_vflogb_s`. It focuses on four-lane behavior across zeros, NaNs, denormal-like encodings, regular finite values, and mixed-lane vectors.

## Important APIs/Data Structures
- `__lsx_vflogb_s(__m128)`: computes the `logb`-style exponent result for four float lanes.
- `__m128`: stores input vectors and expected outputs.
- `ASSERTEQ_32(__LINE__, expected, actual)`: validates all four 32-bit lanes.
- Raw lane initialization through `int *` casts allows exact floating-point payload control.

## Control Flow
- `main` sets up shared test temporaries, but the active path uses only `__m128`.
- Each test case populates the four source lanes and the expected output lanes explicitly.
- The intrinsic is invoked once per case and immediately validated.
- The cases are independent and run sequentially until `return 0`.

## Dependencies
- `../simd_correctness_check.h` for 32-bit SIMD equality checks.
- `<lsxintrin.h>` for `__lsx_vflogb_s`.
- GCC target test machinery for `dg-options`.

## Integration Points
- Meant for the GCC LoongArch LSX backend regression suite.
- Ensures frontend intrinsic parsing, backend instruction selection, and runtime semantics all align for float lanes.
- Mixed-lane vectors exercise lane independence rather than scalarized behavior.

## Risks
- Several inputs are opaque bit patterns rather than readable float constants, so intent must be reconstructed from IEEE-754 decoding.
- Some repeated zero-only cases add little incremental coverage.
- Because comparisons are bitwise, backend changes in NaN canonicalization or signed-zero policy could break the test even if numeric behavior seems plausible.
- Unused generic locals may distract maintainers from the file’s narrow `__m128` focus.

## Test/Build Signals
- Built with `-mlsx -w -fno-strict-aliasing`.
- Uses `ASSERTEQ_32`, so failures point to exact cases by source line.
- Pass status indicates that GCC accepts and lowers `__lsx_vflogb_s` correctly for LSX float vectors.
