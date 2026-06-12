# Research: sources/gcc/libgcc/config/arc/ieee-754/divdf3.S

## Purpose
Implements the generic ARC `__divdf3` helper for IEEE-754 double-precision software division. The routine computes a reciprocal seed from a lookup table, refines it with Newton-Raphson, multiplies by the dividend, and then resolves exact rounding for the rare ambiguous cases.

## Important APIs/Data Structures
Exports `__divdf3` and uses `__divdf3_support` as a debugger-friendly label. It depends on `arc-ieee-754.h` for register aliases and includes a PC-relative `.Ldivtab` of reciprocal polynomial coefficients plus `.L7ff00000` for exponent masking.

## Control Flow
The entry unpacks divisor fields, loads the reciprocal seed, handles denormal or zero divisor paths via `.Ldenorm_dbl1`, and then normalizes the dividend if needed through `.Ldenorm_dbl0`. The main path forms an approximate inverse and quotient, returns immediately when the rounding-safety test passes, and otherwise executes a second-stage remainder comparison before finishing through normal, infinity, NaN, zero, denormal, or underflow exits.

## Dependencies
Depends on `arc-ieee-754.h` and on the ARC multiply instructions abstracted there as `MPYHU`, `MPYH`, and `mpyu`. The table values are baked into assembly rather than referenced from a separate object file.

## Integration Points
Included from [`sources/gcc/libgcc/config/arc/lib1funcs.S`](/home/sansha-2/Github/learn_compiler/sources/gcc/libgcc/config/arc/lib1funcs.S) for the generic ARC soft-float build. It provides the ABI-visible `__divdf3` symbol consumed by GCC-generated double-division code.

## Risks
The algorithm is numerically subtle and relies on exact fixed-point scaling choices across several partial products. Special-case control flow is spread over many labels, so maintenance changes can easily disturb NaN propagation, denormal normalization, or exact-rounding behavior.

## Test/Build Signals
The file contains a disabled debug harness that compares against `__divdf3_c` and aborts on mismatches except tolerated NaN patterns. Strong regression coverage needs denormal operands, `0/0`, `x/0`, `Inf/Inf`, opposite-sign inputs, and borderline rounding cases that reach the slow remainder-based correction path.
