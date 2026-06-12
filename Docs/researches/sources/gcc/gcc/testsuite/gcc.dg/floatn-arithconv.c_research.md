# Research: sources/gcc/gcc/testsuite/gcc.dg/floatn-arithconv.c

## Purpose
Verifies GCC usual arithmetic conversions and conditional-expression type resolution across standard and `_FloatN` families.

## Important APIs/Data Structures
- Headers: #include <float.h>
- Macros/data definitions: __STDC_WANT_IEC_60559_TYPES_EXT__, TEST(VAR, TYPE1, TYPE2, RESTYPE)			\
- Top-level functions: f

## Control Flow
Function `f` expands the `TEST` macro multiple times. Each expansion creates inferred result typedefs for arithmetic and conditional expressions, then forces type equality by declaring the same external object through all three type names.

## Dependencies
- C headers directly included by the test: #include <float.h>.
- DejaGnu target/config dependencies: /* { dg-add-options float32 } */ /* { dg-add-options float64 } */ /* { dg-add-options float32x } */ /* { dg-require-effective-target float32 } */ /* { dg-require-effective-target float64 } */ /* { dg-require-effective-target float32x } */

## Integration Points
- Integrates with compile-only testsuite execution: success is defined by diagnostics and/or dump scans rather than program output.

## Risks
- Target specificity is high: the expected result depends on format macros, integer width, endianness, or other machine properties.

## Test/Build Signals
- Mode: /* { dg-do compile } */
- Options/feature gates: /* { dg-options "" } */ /* { dg-add-options float32 } */ /* { dg-add-options float64 } */ /* { dg-add-options float32x } */
