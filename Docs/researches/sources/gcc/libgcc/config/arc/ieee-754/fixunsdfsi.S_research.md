# Research: sources/gcc/libgcc/config/arc/ieee-754/fixunsdfsi.S

## Purpose
Implements `__fixunsdfsi`, converting a double-precision value to unsigned 32-bit integer on ARC. It truncates toward zero and returns zero for negative or too-small inputs.

## Important APIs/Data Structures
Exports `__fixunsdfsi` and uses the double register mapping from `arc-ieee-754.h`. The core state is the unbiased exponent-derived shift distance and the mantissa with its hidden bit restored.

## Control Flow
If the exponent indicates magnitude below 1.0, `.Lret0or1` or `.Lret0` produces `0` or `1` as appropriate. Otherwise the function restores the hidden bit, shifts the mantissa left or right depending on exponent size, merges high and low words according to endianness, and returns the assembled unsigned integer.

## Dependencies
Depends on `arc-ieee-754.h` and endian-conditional cross-word shifts. The code path uses integer flag tests rather than explicit floating classification helpers.

## Integration Points
Included from `lib1funcs.S` as the soft-float double-to-unsigned-int helper. GCC emits it for casts from `double` to `unsigned int` on ARC without hardware FP conversion.

## Risks
The file has separate early exits for small/negative values but no obvious explicit overflow path, so large positive inputs rely on implicit bit behavior. Endian-sensitive stitching between `DBL0H` and `DBL0L` again makes maintenance delicate.

## Test/Build Signals
The debug block compares against `__fixunsdfsi_c`. Regression tests should include negative inputs, values in `[0,1)`, exact integers, fractional positives, large values near `UINT32_MAX`, and denormals.
