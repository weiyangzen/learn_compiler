# Research: sources/gcc/libgcc/config/arc/ieee-754/eqdf2.S

## Purpose
Implements `__eqdf2`, the double-precision equality comparator helper used by GCC for soft-float comparisons on ARC. It returns its result through condition flags rather than a normal boolean integer.

## Important APIs/Data Structures
Exports hidden function `__eqdf2` and documents its contract in comments: inputs in `DBL0` and `DBL1`, result in the zero flag, clobbering `r12` and flags. It depends on `arc-ieee-754.h` for double-word register naming and endian layout.

## Control Flow
If the high words match, the function fast-paths into low-word comparison while still checking for NaN encodings. If the high words differ, `.Lhighdiff` treats `+0` and `-0` as equal via combined-word tests while ensuring NaNs clear equality.

## Dependencies
Includes `arc-ieee-754.h` and uses ARC condition-code behavior directly. The comments note a special NaN pattern handling difference for non-`__HS__` configurations.

## Integration Points
Included from `lib1funcs.S` as one of the ARC floating-point comparison helpers. GCC-generated equality tests on double values can lower through this symbol.

## Risks
The result is encoded entirely in flags, so callers and maintainers must preserve the intended condition-code interpretation. The NaN-detection sequence is architecture-conditional and easy to regress if ported mechanically.

## Test/Build Signals
The disabled debug block compares against `__eqdf2_c` and aborts on mismatch. Tests should cover equal normals, unequal values with identical high words, `+0` versus `-0`, and NaN cases including FPX-style encodings mentioned in the comment.
