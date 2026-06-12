# Research: sources/gcc/libgcc/config/arc/ieee-754/mulsf3.S

## Purpose
Implements the generic ARC `__mulsf3` helper for IEEE-754 single-precision multiplication. It is the XMAC-oriented version used on ARC targets where that multiply scheduling is beneficial.

## Important APIs/Data Structures
Exports `__mulsf3`, references constants `.L7f800000` and `.L7fffffff`, and uses `arc-ieee-754.h` for shared conventions. The product is carried in `r6:r7` after high and low mantissa multiplies.

## Control Flow
The normal path restores hidden bits, multiplies significands, normalizes the top bit, rounds to nearest-even, and merges sign/exponent. `.Ldenorm_dbl0`, `.Ldenorm_dbl1`, `.Linf_nan_dbl0`, and `.Linf_nan_dbl1` cover denormal and exceptional inputs, while `.Linfinity` and `.Lret_r0` finalize overflow and zero-like outputs.

## Dependencies
Includes `arc-ieee-754.h` and depends on generic ARC multiply instructions, especially `MPYHU`/`mpyu`. It is a sibling of ARC600 and mul64-specific implementations selected from `lib1funcs.S`.

## Integration Points
Included from `lib1funcs.S` as the default single-precision multiply helper for generic ARC soft-float builds. It services compiler-generated `__mulsf3` calls.

## Risks
The file mixes arithmetic and exceptional-case handling closely, and some NaN behavior is encoded through compact sign/xor manipulations. The XMAC-specific scheduling note means edits can have hidden pipeline consequences even when logic appears unchanged.

## Test/Build Signals
The disabled debug wrapper compares against `__mulsf3_c`. Good test coverage includes normal products, subnormal inputs, `Inf * 0`, NaN propagation, signed-zero behavior, and rounding-boundary products.
