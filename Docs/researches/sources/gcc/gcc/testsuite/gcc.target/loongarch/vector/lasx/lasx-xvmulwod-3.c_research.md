# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvmulwod-3.c

## Purpose
This file covers the mixed-form unsigned odd-lane widening multiply intrinsics, analogous to `lasx-xvmulwev-3.c` but for odd lane selection. Its job is to catch typing or lane-selection mistakes in the less common builtin forms.

## Important APIs/Data Structures
- `__lasx_xvmulwod_h_bu_b`
- `__lasx_xvmulwod_d_wu_w`
- `__lasx_xvmulwod_q_du_d`
- `__m256i` vectors and `ASSERTEQ_64` remain the central data and verification mechanisms.

## Control Flow
The file is a long straight-line list of cases. Each case seeds source vectors, computes one mixed-form odd-lane widening multiply, and checks the exact packed result. Cases are grouped by intrinsic family and lean heavily on zero operands, all-ones patterns, and combinations with isolated active odd subelements.

Because the builtin names encode both signedness and source-width details, this file is effectively validating GCC's handling of the intrinsic contract as much as the arithmetic itself.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `dg-options "-mlasx -w -fno-strict-aliasing"`

## Integration Points
- Adds coverage for the odd-lane mixed-form widening multiply subset inside the LoongArch LASX testsuite.
- Strengthens integration between the intrinsic header layer and the backend by validating that the exact builtin chosen by the frontend computes the expected odd-lane widened product.
- Shares common failure formatting and execution behavior with the surrounding SIMD correctness files.

## Risks
- The oracle values are opaque hexadecimal constants, so diagnosing whether a mismatch comes from lane selection, unsigned interpretation, or widening width still requires manual decoding.
- There is no compile-time static assertion or scan-assembler rule to backstop the runtime check.
- Sample diversity is useful but not exhaustive for all odd-lane/source-width combinations.
- The no-strict-aliasing requirement is a real build dependency because the initialization style would otherwise be more fragile.

## Test/Build Signals
- Must compile with LASX enabled.
- A passing execution returns `0` with no output.
- A regression triggers `ASSERTEQ_64` diagnostics and `abort()`, giving the exact source line of the failing test case.
