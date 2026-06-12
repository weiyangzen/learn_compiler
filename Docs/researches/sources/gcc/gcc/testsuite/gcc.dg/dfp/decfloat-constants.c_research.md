# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/decfloat-constants.c

## Purpose
N1150 4: Characteristics of decimal floating types <float.h>. Make sure we are exporting the right values to float.h.

## Important APIs/Data Structures
- Macros: __STDC_WANT_DEC_FP__

## Control Flow
Pure compile-time gatekeeping: preprocessor conditionals validate macro visibility and emit `#error` if the front end or headers expose the wrong contract.

## Dependencies
- Includes: dfp-dbg.h, float.h.

## Integration Points
- Consumes in-manifest helper/source fixtures: dfp-dbg.h.
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Build signal is simple successful compilation under the stated options.
