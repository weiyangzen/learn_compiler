# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-9.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a compile { target int128 unit rather than as production library code. The top-of-file comments frame the case around `PR sanitizer/77823`.

## Important APIs/data structures
- Defined routines: foo, bar, baz, boo.
- Declared routine surface: __attribute__.
- Key types and data carriers: w.
- Attributes or standard attributes exercised: vector_size(32.

## Control flow
Execution starts from foo, bar, baz, boo when the harness compiles, runs, or imports this file. Visible control constructs include 4 return.

## Dependencies
Forward or external APIs referenced in this file: __attribute__.

## Integration points
DejaGnu action: compile { target int128. Primary harness options: -fsanitize=undefined -Wno-psabi -w. The test contract is encoded inline in `shift-9.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 30 source lines, 1 dg-do markers, 1 dg-options markers, 4 function bodies.
