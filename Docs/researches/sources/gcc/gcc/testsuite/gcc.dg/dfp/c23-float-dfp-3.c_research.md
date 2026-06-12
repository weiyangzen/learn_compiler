# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-float-dfp-3.c

## Purpose
Test DFP macros defined in <float.h> with DFP support.  TR 24732

## Important APIs/Data Structures
- Macros: __STDC_WANT_DEC_FP__

## Control Flow
Pure compile-time gatekeeping: preprocessor conditionals validate macro visibility and emit `#error` if the front end or headers expose the wrong contract.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=c23.
- Includes: float.h.

## Integration Points
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=c23.
