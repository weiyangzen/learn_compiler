# Research: sources/gcc/libgcc/config/arc/ieee-754/extendsfdf2.S

## Purpose
Implements `__extendsfdf2`, converting a single-precision IEEE-754 value into double precision on ARC. It preserves zeros, infinities, NaNs, and denormals while expanding the exponent and significand fields.

## Important APIs/Data Structures
Exports `__extendsfdf2` and relies on `arc-ieee-754.h` for endian-sensitive `DBL0H/DBL0L` mapping. The main implicit data structure is the source bit layout: sign bit, 8-bit exponent, and 23-bit fraction.

## Control Flow
The normal path doubles the source to expose the exponent, uses `norm` to distinguish regular inputs from special encodings, and then shifts the significand into double layout while bias-adjusting the exponent by `0x38000000`. `.Linf_nan_denorm_0` handles zero, denormal normalization, infinities, and NaNs, with separate little-endian and big-endian emission sequences.

## Dependencies
Includes `arc-ieee-754.h` and assumes ARC integer shift/normalize instructions. Endian-specific code blocks are compiled based on `__LITTLE_ENDIAN__`.

## Integration Points
Included from `lib1funcs.S` as the soft-float widening helper. GCC emits `__extendsfdf2` when float values need to be promoted to double on targets without hardware conversion support.

## Risks
The implementation has distinct big-endian and little-endian packing logic, so changes must be mirrored carefully. NaN handling intentionally preserves hardware-interoperability quirks, which could be lost in an over-simplified rewrite.

## Test/Build Signals
A debug block compares against `__extendsfdf2_c`. Useful tests include smallest/largest normals, subnormals, signed zeros, infinities, signaling and quiet NaNs, and both supported endian modes.
