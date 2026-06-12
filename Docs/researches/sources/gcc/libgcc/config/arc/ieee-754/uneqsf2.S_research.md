# Research: sources/gcc/libgcc/config/arc/ieee-754/uneqsf2.S

## Purpose
Implements `__uneqsf2`, the single-precision unordered-or-equal predicate helper for ARC. It treats NaN participation as true in addition to exact or signed-zero equality.

## Important APIs/Data Structures
Exports hidden function `__uneqsf2`, works on packed float values in `r0` and `r1`, and returns via flags. The literal `0x7fc00000` is used to detect NaN-class encodings.

## Control Flow
The function checks both operands against the NaN mask, treating any NaN as success for the predicate. If neither is NaN, it falls back to a compare that treats bitwise equality and signed-zero equivalence as equal.

## Dependencies
Includes `arc-ieee-754.h` for shared conventions. It is the single-precision analogue of `uneqdf2.S`.

## Integration Points
Included from `lib1funcs.S` to support GCC predicates implementing `unordered || equal` on float operands. It complements `eqsf2.S` and `ordsf2.S`.

## Risks
The code is very compact and depends on exact flag behavior after chained `bic` and `cmp` instructions. Literal NaN masking can obscure support expectations for non-canonical NaN payloads.

## Test/Build Signals
The debug path compares against the combination of equality and unordered C helpers. Tests should include normals, `+0/-0`, NaNs in either operand, and unequal non-NaN values.
