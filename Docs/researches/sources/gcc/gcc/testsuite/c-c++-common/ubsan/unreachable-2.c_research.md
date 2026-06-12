# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/unreachable-2.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `unreachable` testcase family and is exercised as a run unit rather than as production library code.

## Important APIs/data structures
- Defined routines: main.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 1 if, 1 return.

## Dependencies
Compiler builtins referenced directly: __builtin_unreachable.

## Integration points
DejaGnu action: run. Primary harness options: -fsanitize=unreachable. Skip gates: { *-*-*. The test contract is encoded inline in `unreachable-2.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 14 source lines, 1 dg-do markers, 1 dg-options markers, 1 dg-skip-if markers, 1 function bodies.
