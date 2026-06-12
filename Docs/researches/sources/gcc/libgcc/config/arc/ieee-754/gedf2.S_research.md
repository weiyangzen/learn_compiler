# Research: sources/gcc/libgcc/config/arc/ieee-754/gedf2.S

## Purpose
Implements `__gedf2`, the ARC soft-float double-precision greater-or-equal comparator. It returns its answer through condition flags intended for the `hs` condition.

## Important APIs/Data Structures
Exports hidden function `__gedf2` and documents its flag contract in comments. It uses `DBL0*`/`DBL1*` register aliases from `arc-ieee-754.h` and treats NaN detection as part of flag generation.

## Control Flow
The function first distinguishes non-negative and negative comparison domains. Positive-domain values compare directly after NaN checks, negative-domain values reverse the compare direction, and `.L0`/`.Lcheck_0` special-case signed zero so `+0` and `-0` compare as equal.

## Dependencies
Includes `arc-ieee-754.h` and depends on ARC condition-code semantics rather than scalar return values. It is paired logically with `gtdf2.S`, `eqdf2.S`, and `orddf2.S`.

## Integration Points
Included from `lib1funcs.S` as one of the floating comparison helpers emitted by GCC for relational operations on doubles. Callers are expected to inspect the carry flag using `hs`.

## Risks
The sign-domain split makes the code compact but easy to misread, especially around reversed comparisons for negative values. Because results are flag-based, any wrapper that assumes a conventional integer return will mis-handle the function.

## Test/Build Signals
The debug scaffold compares against `__gedf2_c`. Tests should cover positive and negative operands, signed zero, equal values, NaNs, and cross-sign comparisons around zero.
