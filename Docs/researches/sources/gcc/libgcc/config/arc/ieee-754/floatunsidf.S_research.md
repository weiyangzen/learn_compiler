# Research: sources/gcc/libgcc/config/arc/ieee-754/floatunsidf.S

## Purpose
Implements `__floatunsidf`, converting an unsigned 32-bit integer into IEEE-754 double precision on ARC.

## Important APIs/Data Structures
Exports `__floatunsidf` and uses `arc-ieee-754.h` for endian-aware double-word result placement. The main derived values are the leading-zero count, exponent bias adjustment, and shifted mantissa fragments.

## Control Flow
The function returns an all-zero double for input zero, otherwise normalizes the input, computes the target exponent from the top set bit, shifts the integer across `DBL0H` and `DBL0L`, and packs the exponent into the high word. There is no special exceptional path because every unsigned 32-bit integer is exactly representable in double precision.

## Dependencies
Depends on `arc-ieee-754.h` and endian-specific packing branches. It uses ARC integer normalize and shift instructions only.

## Integration Points
Included from `lib1funcs.S` as the unsigned-int to double helper. GCC lowers casts from `unsigned int` to `double` to this symbol in soft-float mode.

## Risks
The implementation is compact but relies on negative constants and condition-code behavior that are not self-evident. Endian divergence means one branch can silently drift if only one configuration is tested.

## Test/Build Signals
The debug wrapper compares against `__floatunsidf_c`. Tests should cover zero, exact powers of two, `UINT32_MAX`, and representative values that place payload bits in both the high and low parts of the double significand.
