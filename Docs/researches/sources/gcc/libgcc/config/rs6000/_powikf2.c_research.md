# Research: sources/gcc/libgcc/config/rs6000/_powikf2.c

## Purpose
Implements integer-exponent power for PowerPC IEEE-128 values using exponentiation by squaring.

## Important APIs/data structures
- Exports `__powikf2`, or aliases it to `__powikf2_sw` when hardware dispatch is enabled.
- Uses `TFtype` and `SItype_ppc` from `quad-float128.h`.

## Control flow
- Normalizes the exponent to an unsigned magnitude, seeds the result with either `x` or `1`, squares `x` while shifting the exponent, and multiplies into the accumulator when the current bit is set.
- Negative exponents invert the final result.

## Dependencies
- Includes `soft-fp.h` and `quad-float128.h`.

## Integration points
- Feeds the PowerPC float128 builtin expansion for integer powers and is referenced by the ifunc resolver layer.

## Risks
- Large negative exponents depend on the underlying `TFtype` division behavior.
- The implementation is correct but intentionally generic; it does not special-case NaNs, zeros, or infinities locally.

## Test/build signals
- Tests should cover zero exponent, odd/even positive exponents, negative exponents, and special values such as `0`, `-1`, `inf`, and `NaN`.

