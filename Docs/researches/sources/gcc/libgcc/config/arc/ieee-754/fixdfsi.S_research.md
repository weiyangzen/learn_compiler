# Research: sources/gcc/libgcc/config/arc/ieee-754/fixdfsi.S

## Purpose
Implements `__fixdfsi`, converting a double-precision value to signed 32-bit integer on ARC. It performs truncation toward zero while reconstructing the integer from exponent and mantissa bits.

## Important APIs/Data Structures
Exports `__fixdfsi` and uses `arc-ieee-754.h` for double-word register aliases. The important derived values are the unbiased shift count in `r2/r3` and the reconstructed mantissa with the hidden bit restored.

## Control Flow
The routine first detects magnitudes below 1.0 via the exponent sign bit path `.Lret0or1`, which returns `0`, `1`, or `-1` depending on sign and threshold. Otherwise it extracts the exponent, restores the hidden bit, shifts left or right depending on the exponent distance from the integer point, merges low-word bits when required, and finally negates for negative inputs.

## Dependencies
Includes `arc-ieee-754.h` and uses endian-conditional code to combine `DBL0H` and `DBL0L` correctly when left shifts span the word boundary. It assumes standard ARC integer shifts and flags.

## Integration Points
Included from `lib1funcs.S` as the double-to-int conversion helper. GCC emits this symbol when casting double to signed int in soft-float mode.

## Risks
The function appears not to saturate or trap explicitly on large out-of-range inputs, so behavior depends on the bit-manipulation path and the ABI's expectations for libgcc conversions. Endian-specific cross-word shifting is another concentrated source of subtle bugs.

## Test/Build Signals
The debug wrapper compares against `__fixdfsi_c`. Regression cases should include values in `(-1,1)`, exact integers, negative numbers, boundary magnitudes near 31 bits, denormals, and large inputs where overflow semantics matter.
