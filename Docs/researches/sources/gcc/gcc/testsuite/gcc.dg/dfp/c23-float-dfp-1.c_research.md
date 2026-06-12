# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-float-dfp-1.c

## Purpose
Test DFP macros defined in <float.h> with DFP support.

## Important APIs/Data Structures
- The file is intentionally minimal and relies on top-level declarations or expressions rather than reusable helpers.

## Control Flow
Pure preprocessor flow: `<float.h>` is included and a series of `#ifndef` / `#ifdef` checks reject missing C23 decimal macros or legacy TR 24732-only names that should not appear.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -std=c23.
- Includes: float.h.

## Integration Points
- Referenced by in-manifest consumers: sources/gcc/gcc/testsuite/gcc.dg/dfp/c23-float-dfp-2.c, sources/gcc/gcc/testsuite/gcc.dg/dfp/ts18661-2-float-dfp-1.c.
- Exercises GCC C front-end support for decimal floating-point tokens, keywords, feature-test macros, and standards-mode diagnostics.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
- Active options: -std=c23.
