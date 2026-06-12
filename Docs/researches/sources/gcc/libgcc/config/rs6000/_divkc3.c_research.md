# Research: sources/gcc/libgcc/config/rs6000/_divkc3.c

## Purpose
Implements complex IEEE-128 division for PowerPC, including scaling logic to reduce overflow and underflow during intermediate computations.

## Important APIs/data structures
- Exports `__divkc3`, or `__divkc3_sw` when hardware float128 support exists and the ifunc layer will dispatch later.
- Uses `TFtype` and `TCtype` from `quad-float128.h`.
- Defines range-control constants such as `RBIG`, `RMIN`, `RMIN2`, `RMINSCAL`, and `RMAX2`.

## Control flow
- Chooses the dominant denominator component by comparing `fabs(c)` and `fabs(d)`.
- Rescales operands when denominator or numerator magnitudes make overflow/underflow likely, then computes ratio/denominator and uses one of two quotient formulas depending on whether the ratio is subnormal.
- If both real and imaginary outputs become NaN, it reconstructs mathematically expected infinity or zero cases for zero denominators and infinite/finite mixtures.

## Dependencies
- Includes `soft-fp.h` and `quad-float128.h`.
- Uses target builtins for `copysign`, `fabs`, NaN/infinity tests, and the exact floating type selected by `quad-float128.h`.

## Integration points
- Forms the software or fallback side of PowerPC float128 complex division and is referenced by `float128-ifunc.c`.

## Risks
- Numerical-stability logic is subtle; changes to scaling thresholds can introduce silent precision regressions.
- Behavior differs slightly depending on whether `TFtype` maps to `_Float128` or IEEE `long double`.

## Test/build signals
- Important tests cover near-overflow denominators, tiny subnormal denominators, `inf/finite`, `finite/inf`, and `0+0i` denominator cases.
- Build should be validated both with and without `FLOAT128_HW_INSNS`.

