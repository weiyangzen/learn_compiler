# Research: sources/gcc/libgcc/config/arc/ieee-754/muldf3.S

## Purpose
Implements the generic ARC `__muldf3` helper for IEEE-754 double-precision multiplication. It is tuned for ARC700/XMAC-style scheduling and supplies libgcc with a software double multiply path.

## Important APIs/Data Structures
Exports `__muldf3` and a debugger-friendly `__muldf3_support` label. It depends on `arc-ieee-754.h`, uses exponent mask constant `.L7ff00000`, and forms the product as a three-word fraction assembled from multiple partial multiplies.

## Control Flow
The entry computes partial products for low and high significand pieces, classifies both operands, and diverts to denormal or exceptional handlers as needed. The normal completion path biases the exponent, normalizes the fraction, rounds to nearest-even, and uses `.Linf_denorm`, `.Lround_frac`, and `.Linf` for overflow and underflow handling.

## Dependencies
Includes `arc-ieee-754.h` and assumes the generic ARC multiply instructions abstracted there. It is one of several target-specific `__muldf3` bodies that `lib1funcs.S` selects conditionally.

## Integration Points
Included from `lib1funcs.S` for the generic ARC soft-float configuration. It fills the ABI-visible `__muldf3` slot used by generated code and potentially by other libgcc routines.

## Risks
The code is explicitly scheduled around XMAC stall rules, so retiming or instruction substitution can hurt correctness or performance. Denormal normalization swaps operands and re-enters the main body, adding control-flow complexity.

## Test/Build Signals
The debug block compares against `__muldf3_c`. Relevant tests include NaN/Inf cases, `Inf * 0`, denormal times normal, tie-to-even rounding, overflow to infinity, and underflow to denormal or zero.
