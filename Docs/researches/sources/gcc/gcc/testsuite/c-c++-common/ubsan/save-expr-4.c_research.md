# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/save-expr-4.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `save-expr` testcase family and is exercised as a compile unit rather than as production library code.

## Important APIs/data structures
- Defined routines: foo, bar.
- Declared routine surface: return.

## Control flow
Execution starts from foo, bar when the harness compiles, runs, or imports this file. Visible control constructs include 2 return.

## Dependencies
Forward or external APIs referenced in this file: return.

## Integration points
DejaGnu action: compile. Primary harness options: -fsanitize=shift -Wall -Werror -O. The test contract is encoded inline in `save-expr-4.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text.

## Test/build signals
Build/test signals visible in the file: 16 source lines, 1 dg-do markers, 1 dg-options markers, 2 function bodies.
