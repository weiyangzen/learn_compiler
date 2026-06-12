# Research: sources/gcc/libgcc/config/arc/ieee-754/orddf2.S

## Purpose
Implements `__orddf2`, the ordered-comparison helper that reports whether two double operands are both non-NaN. It exposes the answer through the carry flag.

## Important APIs/Data Structures
Exports hidden function `__orddf2` and documents that it clobbers `r12` and flags. It uses `arc-ieee-754.h` for double register aliases and checks NaN status through masked exponent/fraction bits.

## Control Flow
The function is intentionally tiny: it checks the first operand for NaN, then the second, and returns with carry set if either operand is unordered. There are no magnitude or sign comparisons because only NaN classification matters.

## Dependencies
Includes `arc-ieee-754.h` and depends on ARC flag semantics for callers to interpret the result. It is the ordered counterpart to `uneqdf2.S`.

## Integration Points
Included from `lib1funcs.S` for GCC-generated `ordered` floating predicates on doubles. Other compare helpers may also conceptually depend on the same NaN-classification rules.

## Risks
Because the result is only in flags, misuse by non-compiler-generated callers is easy. The condensed implementation also hides the fact that identical NaN payloads still count as unordered.

## Test/Build Signals
The debug path compares against `__unorddf2_c` with inverted expectations. Tests should cover ordinary numbers, infinities, zeros, and both quiet and signaling NaN inputs.
