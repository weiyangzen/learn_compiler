# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/shift-6.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `shift` testcase family and is exercised as a run { target int32plus unit rather than as production library code. The top-of-file comments frame the case around `PR sanitizer/58413`.

## Important APIs/data structures
- Defined routines: main.

## Control flow
Execution starts from main when the harness compiles, runs, or imports this file. Visible control constructs include 1 switch, 1 if, 2 return.

## Dependencies
Compiler builtins referenced directly: __builtin_abort.

## Integration points
DejaGnu action: run { target int32plus. Primary harness options: -fsanitize=shift -w -fno-sanitize-recover=shift. The test contract is encoded inline in `shift-6.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 30 source lines, 1 dg-do markers, 1 dg-options markers, 1 function bodies.
