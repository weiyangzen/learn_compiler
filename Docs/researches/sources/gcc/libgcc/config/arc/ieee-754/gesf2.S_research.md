# Research: sources/gcc/libgcc/config/arc/ieee-754/gesf2.S

## Purpose
Implements `__gesf2`, the single-precision greater-or-equal comparison helper for ARC soft-float code. Its result is encoded in flags for use with the `hs` condition.

## Important APIs/Data Structures
Exports hidden function `__gesf2`, takes inputs in `r0` and `r1`, and clobbers `r12` and flags. NaN detection is based on exponent/fraction masks embedded directly in the instruction stream.

## Control Flow
The function separates non-negative and negative cases, checking for NaNs before comparing. Negative comparisons reverse operand order, and `.L0` ensures `-0` is treated equivalently to `+0`.

## Dependencies
Includes `arc-ieee-754.h` only for shared conventions; the routine otherwise operates directly on packed single-precision values. It relies on callers using condition codes instead of an integer result.

## Integration Points
Included through `lib1funcs.S` as the ARC `float >=` helper. GCC-generated relational comparisons in soft-float mode can lower through this symbol.

## Risks
The flag-return interface is implicit and easy to misuse outside compiler-generated call patterns. Like the double version, the reversed ordering for negative numbers is compact but maintenance-hostile.

## Test/Build Signals
The debug harness compares against `__gesf2_c`. Tests should include NaNs, signed zero pairs, equal normals, mixed-sign inputs, and strictly ordered negative values.
