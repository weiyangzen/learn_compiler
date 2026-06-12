# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vmini-1.c

## Purpose
This file tests signed LSX vector minimum-with-immediate intrinsics. Each intrinsic computes the signed minimum between every lane of an input vector and a literal immediate. The file contains 42 checks across 313 lines.

## Important APIs/Data Structures
- `__m128i`
- `__lsx_vmini_b`
- `__lsx_vmini_h`
- `__lsx_vmini_w`
- `__lsx_vmini_d`
- `ASSERTEQ_64`

Negative immediates appear heavily, which is consistent with signed min behavior and helps probe sign handling during immediate lowering.

## Control Flow
The function is straight-line test code grouped by width:
1. byte immediate minima
2. halfword immediate minima
3. word immediate minima
4. doubleword immediate minima

Every case writes one input vector and one expected result, invokes a `vmini_*` intrinsic with a literal immediate, and checks the exact output. The resulting vectors often become uniform repeated immediates when the immediate is smaller than all lanes.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu options `-mlsx -w -fno-strict-aliasing`

## Integration Points
This file exercises the immediate-form signed min API surface, compiler constant handling, and backend lowering for per-lane signed minima against literals. It complements the vector-vector signed min file by validating a different operand form that can have different encoding constraints.

## Risks
- Immediate coverage is selective, not exhaustive.
- The file assumes readers understand that immediate comparison is per lane, not scalar over the whole vector.
- Large numbers of repeated literal patterns can hide a mistaken expected value during review.

## Test/Build Signals
- Build signal for acceptance of signed `vmini_*` intrinsic syntax and immediate ranges used here.
- Runtime signal for signed per-lane minimum behavior against constants.
- Comparative signal against `lsx-vmaxi-1.c` and `lsx-vmin-1.c` for diagnosing immediate-form versus general compare logic regressions.
