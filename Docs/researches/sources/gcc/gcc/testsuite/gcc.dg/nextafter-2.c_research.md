# Research: sources/gcc/gcc/testsuite/gcc.dg/nextafter-2.c

## Purpose
This file is a GCC testsuite testcase for math builtin folding. It validates that compiled code executes with the expected semantics on the selected target configuration. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Macro surface: `NO_LONG_DOUBLE`, `_NEXT_AFTER_2`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. Execution flow uses `for` loops, `if` guards to drive the runtime assertion path, typically ending in `abort` or a value check when GCC miscompiles the testcase.

## Dependencies
Direct textual dependencies are `<stdlib.h>`, `<math.h>`, `"nextafter-1.c"`. Harness-level dependencies come from `dg-require-effective-target` (c99_runtime); `dg-options` ("-O2 -fno-builtin"); `dg-add-options` (ieee). Because this is a `dg-do run` style test, it depends on the execution environment matching the target assumptions encoded in the directives.

## Integration Points
Quoted includes make the testcase span multiple listed source files, so header/source pairing is part of the contract.

## Risks
Runtime tests can be target-sensitive because alignment, FP model, ABI width, or profiling support may differ across ports, even when the core bug is fixed.

## Test/Build Signals
Primary harness mode: `run`. Compiler flag signal: `"-O2 -fno-builtin"`; `ieee`.
