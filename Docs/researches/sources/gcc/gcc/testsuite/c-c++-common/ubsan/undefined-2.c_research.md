# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/undefined-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `undefined` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: foo, main.
- Attributes or standard attributes exercised: noinline, noclone.

## Control flow
Execution starts from foo, main when the harness compiles, runs, or imports this file. Visible control constructs include 2 return.

## Dependencies
The source is largely self-contained and relies mostly on the DejaGnu harness plus GCC front-end or middle-end behavior being tested.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=undefined -fno-sanitize-recover=signed-integer-overflow. Additional options: -std=gnu11" { target c, -std=c++11" { target c++. The test contract is encoded inline in `undefined-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets.

## Test/build signals
Build/test signals visible in the file: 22 source lines, 1 dg-do markers, 1 dg-options markers, 2 dg-additional-options markers, 2 function bodies.
