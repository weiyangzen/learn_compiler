# Research: sources/gcc/gcc/testsuite/c-c++-common/ubsan/signed1bitfield-1.c

## Purpose
This file contributes GCC testsuite coverage for UndefinedBehaviorSanitizer instrumentation and diagnostics. It belongs to the `signed1bitfield` testcase family and is exercised as a run unit rather than as production library code. The top-of-file comments frame the case around `PR tree-optimization/115154 This was being miscompiled with -fsanitize=undefined due to `(signed:1)(t 5)` being transformed into `-((signed:1)t)` which is undef`.

## Important APIs/data structures
- Defined routines: check, main.
- Declared routine surface: check.
- Key types and data carriers: s.
- Attributes or standard attributes exercised: noinline.

## Control flow
Execution starts from check, main when the harness compiles, runs, or imports this file. Visible control constructs include 1 if.

## Dependencies
Forward or external APIs referenced in this file: check. Compiler builtins referenced directly: __builtin_abort.

## Integration points
DejaGnu action: run. Primary harness options: -O2 -fsanitize=undefined. The test contract is encoded inline in `signed1bitfield-1.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
Optimization-sensitive expectations can move when folding, inlining, or late simplification changes the shape of the code under test. Sanitizer tests are sensitive to instrumentation placement and runtime wording, so small implementation changes can alter both behavior and diagnostic text. Attribute parsing and target-specific attribute applicability can change across language modes and targets. Direct builtin use couples the testcase to exact front-end lowering and builtin semantics rather than just source-level behavior.

## Test/build signals
Build/test signals visible in the file: 25 source lines, 1 dg-do markers, 1 dg-options markers, 2 function bodies.
