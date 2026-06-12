# Research: sources/gcc/gcc/testsuite/gcc.dg/float-exact-1.c

## Purpose
Validates exact rounding of decimal floating constants at hard halfway and near-halfway cases for `float`, `double`, and `long double` when the target uses specific IEEE-like formats.

## Important APIs/Data Structures
- Headers: #include <float.h>
- Top-level functions: main
- Key data structures: large tables of `static const` decimal literals paired with hexadecimal expected values, gated by `FLT_*`, `DBL_*`, and `LDBL_*` format macros.

## Control Flow
The file is mostly static constant setup guarded by target format macros. `main` compares each decimal literal against its expected hexadecimal neighbor value for supported formats and aborts on the first mismatch, otherwise exits successfully.

## Dependencies
- C headers directly included by the test: #include <float.h>.
- DejaGnu target/config dependencies: /* { dg-add-options ieee } */

## Integration Points
- Integrates with the runtime branch of the GCC testsuite: the executable must be built and run successfully under DejaGnu.
- The `ieee` testsuite option ties the file to targets and option sets that preserve IEEE floating semantics closely enough for the expected behavior.

## Risks
- Target specificity is high: the expected result depends on format macros, integer width, endianness, or other machine properties.
- Floating edge cases around signed zero, rounding mode assumptions, and NaN handling make the test sensitive to non-IEEE behavior or aggressive math flags.

## Test/Build Signals
- Mode: /* { dg-do run } */
- Options/feature gates: /* { dg-options "-w" } */ /* { dg-add-options ieee } */
