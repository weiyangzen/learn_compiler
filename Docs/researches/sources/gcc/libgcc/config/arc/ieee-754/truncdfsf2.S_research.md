# Research: sources/gcc/libgcc/config/arc/ieee-754/truncdfsf2.S

## Purpose
Implements `__truncdfsf2`, narrowing an IEEE-754 double to single precision on ARC. It handles rounding, underflow to denormal or zero, overflow to infinity, and NaN payload conversion.

## Important APIs/Data Structures
Exports `__truncdfsf2` and uses `arc-ieee-754.h` for double register aliases. Important encoded structures are the source exponent in `r2`, the adjusted target exponent in `r12`, and guard/sticky information compressed from `DBL0H` and `DBL0L`.

## Control Flow
The main path extracts the double exponent, converts it into single-precision bias space, and either performs normal rounding and packing or branches to `.Lill_exp` for denormal/overflow class handling. `.Ldenorm0`, `.Lzero`, and `.Linf_nan` handle subnormal outputs, underflow to signed zero, and infinity/NaN mapping respectively.

## Dependencies
Includes `arc-ieee-754.h` and relies on raw bit shifts rather than calling generic floating-pack helpers. The comments note an intentional interoperability accommodation for NaN encodings coming from hardware double precision.

## Integration Points
Included by `lib1funcs.S` as the double-to-float narrowing helper. GCC uses this symbol when converting `double` to `float` in soft-float builds.

## Risks
The rounding logic compresses guard and sticky information aggressively, so off-by-one mistakes would show up only on edge cases. NaN compatibility behavior is deliberately looser than a strict single-format interpretation, which maintainers could inadvertently break.

## Test/Build Signals
The debug wrapper compares against `__truncdfsf2_c`. Important tests include normal narrowing with and without rounding, smallest and largest denormals, overflow to infinity, signed zero, and NaNs with payload bits only in the low double word.
