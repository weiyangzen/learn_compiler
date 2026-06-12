# Research: sources/gcc/libgcc/config/arc/ieee-754/gtsf2.S

## Purpose
Implements `__gtsf2`, the strict-greater-than helper for single-precision ARC soft-float comparisons. The result is exposed through flags for use with the `hi` condition.

## Important APIs/Data Structures
Exports hidden function `__gtsf2` and accepts packed float operands in `r0` and `r1`. It uses inline exponent/fraction masking to detect NaNs and split sign domains.

## Control Flow
The positive path compares operands directly after NaN checks. The negative path reverses operand order, and `.L0` treats `+0` and `-0` as non-ordered for strict-greater semantics.

## Dependencies
Includes `arc-ieee-754.h` for consistency with the rest of the ARC float helper set, though the implementation is mostly self-contained bit logic. It is coupled semantically to `gesf2.S`, `eqsf2.S`, and `ordsf2.S`.

## Integration Points
Included from `lib1funcs.S` and used by GCC-generated `float > float` operations in soft-float mode. Consumers are expected to branch on flags, not a scalar return.

## Risks
The zero/negative handling is concise but opaque, and the no-scalar-return contract makes accidental wrapper misuse likely. NaN cases depend on preserving flag semantics exactly.

## Test/Build Signals
The disabled debug harness compares against `__gtsf2_c`. Useful tests include equal values, NaNs, signed zero, mixed signs, and ordered negative numbers where raw integer compare order is inverted.
