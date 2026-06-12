# Research: sources/gcc/gcc/testsuite/gcc.dg/bitint-123.c

## Purpose
Runtime check that volatile loads from standard integers and very wide unsigned `_BitInt(4096)` values round-trip accurately when converted to `_Float64` for equality comparison.

## Important APIs/Data Structures
Macro `CHECK(x, y)` compares `_Float64` casts of a value and its volatile copy, and `main` creates one standard integer case plus optional 4096-bit cases `c` through `f`.

## Control Flow
`main` forms one ordinary integer case and, when supported, two 4096-bit cases created by shifting a 53-bit pattern to different magnitudes. Each is copied through a `volatile` variable before the `_Float64` comparisons.

## Dependencies
Requires `float64` runtime support via `dg-add-options float64` and optional `__BITINT_MAXWIDTH__ >= 4096`.

## Integration Points
Exercises volatile load/store handling, integer-to-`_Float64` conversion, and consistent treatment of equal `_BitInt` values across optimization.

## Risks
The test is sensitive to missed volatile semantics or inconsistent conversion helpers for large widths.

## Test/Build Signals
Runtime signal. `CHECK` aborts if either the value or the value-plus-one comparison diverges.
