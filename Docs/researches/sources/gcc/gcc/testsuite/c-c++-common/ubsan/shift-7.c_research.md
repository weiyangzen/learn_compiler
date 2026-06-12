# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-7.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: __attribute__, main.
- Declared routine surface: asm, foo, bar.
- Attributes or standard attributes exercised: noinline, noclone.

## Control flow
Execution starts from __attribute__, main when the harness compiles, runs, or imports this file. Visible control constructs include 2 for, 2 return.

## Dependencies
Forward or external APIs referenced in this file: asm, foo, bar.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=undefined. The test contract is encoded inline in `shift-7.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 27 source lines, 1 dg-do markers, 1 dg-options markers, 2 function bodies.
