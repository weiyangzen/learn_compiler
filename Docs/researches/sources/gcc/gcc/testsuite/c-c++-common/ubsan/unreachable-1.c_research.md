# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/unreachable-1.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `unreachable` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: main.
- Declared routine surface: __builtin_unreachable.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file.

## Dependencies
Forward or external APIs referenced in this file: __builtin_unreachable. Compiler builtins referenced directly: __builtin_unreachable.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=unreachable. The test contract is encoded inline in `unreachable-1.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 10 source lines, 1 dg-do markers, 1 dg-options markers, 1 function bodies.
