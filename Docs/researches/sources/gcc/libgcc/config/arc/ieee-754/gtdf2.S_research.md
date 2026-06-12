# Research: sources/gcc/libgcc/config/arc/ieee-754/gtdf2.S

## Purpose
Implements `__gtdf2`, the ARC soft-float double-precision strict-greater-than comparator. It returns its result through the `hi` condition encoded in the carry and zero flags.

## Important APIs/Data Structures
Exports hidden function `__gtdf2` and uses `arc-ieee-754.h` for double register aliases. Its main internal state is the sign-domain split and NaN detection performed via masked exponent/fraction checks.

## Control Flow
Non-negative values compare directly after NaN screening, while negative values reverse the compare direction so more-negative encodings map correctly. `.L0` and `.Lcheck_0` special-case `+0` versus `-0` to ensure neither is reported strictly greater than the other.

## Dependencies
Includes `arc-ieee-754.h` and depends on ARC condition-code behavior. It complements `gedf2.S` and shares the same flag-based calling style.

## Integration Points
Included from `lib1funcs.S` as the helper behind soft-float double `>` comparisons. Callers use the resulting flags with the `hi` condition.

## Risks
Correctness depends on subtle flag sequencing, especially because NaN handling intentionally sets carry while zero may remain unspecified on some paths. The signed-zero checks are also non-obvious and could be broken by simplification attempts.

## Test/Build Signals
The debug block compares against `__gtdf2_c`. Regression tests should cover positive and negative ordered pairs, equal operands, both zero signs, and NaN participation in either operand.
