# Research: sources/gcc/libgcc/config/arc/ieee-754/floatsidf.S

## Purpose
Implements `__floatsidf`, converting a signed 32-bit integer into IEEE-754 double precision on ARC.

## Important APIs/Data Structures
Exports `__floatsidf` and uses `arc-ieee-754.h` for `DBL0H/DBL0L` register mapping. Important transient data includes the absolute input, leading-zero count from `norm`, and the synthesized exponent bias adjustment.

## Control Flow
The routine takes the absolute value, immediately returns zero if the input is zero, normalizes to find the highest set bit, derives the double exponent from that position, and shifts the integer into the double fraction field. The final sign is encoded implicitly by the behavior of `abs.f` and the construction of the high word.

## Dependencies
Depends on `arc-ieee-754.h` and endian-specific packing code. It uses ARC `norm`, shifts, and flag-setting arithmetic instead of calling shared helper code.

## Integration Points
Included by `lib1funcs.S` as the signed-int to double conversion helper. GCC-generated integer promotion to double reaches this symbol in soft-float builds.

## Risks
The exponent bias math is encoded as negative constants and condition-code tricks, which are efficient but opaque. Endian packing differs by preprocessor branch, so changes require dual-path review.

## Test/Build Signals
The debug wrapper compares against `__floatsidf_c`. Tests should cover zero, one, powers of two, negative values including `INT_MIN`, and values whose binary representation fills different parts of the double significand.
