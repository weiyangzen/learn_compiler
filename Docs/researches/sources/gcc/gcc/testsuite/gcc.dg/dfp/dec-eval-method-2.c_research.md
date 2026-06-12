# Research: sources/gcc/gcc/testsuite/gcc.dg/dfp/dec-eval-method-2.c

## Purpose
N1107 4: Characteristics of decimal floating types <float.h>.

## Important APIs/Data Structures
- The file is intentionally minimal and relies on top-level declarations or expressions rather than reusable helpers.

## Control Flow
Pure compile-time gatekeeping: preprocessor conditionals validate macro visibility and emit `#error` if the front end or headers expose the wrong contract.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -D__STDC_WANT_DEC_FP__.
- Includes: float.h.

## Integration Points
- Exercises decimal floating-point parsing, semantics, code generation, or diagnostics inside the GCC testsuite.

## Risks
- The file usually targets a narrow regression window, so small front-end or middle-end changes can reintroduce the historical bug with little surrounding context.
- Minimal tests intentionally underspecify unrelated behavior; they are good tripwires but not broad semantic coverage.

## Test/Build Signals
- Harness action: compile }.
- Active options: -D__STDC_WANT_DEC_FP__.
