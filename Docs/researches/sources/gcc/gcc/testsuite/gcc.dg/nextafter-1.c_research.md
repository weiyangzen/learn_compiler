# Research: sources/gcc/gcc/testsuite/gcc.dg/nextafter-1.c

## Purpose
This file is a GCC testsuite testcase for math builtin folding. It validates that compiled code executes with the expected semantics on the selected target configuration. The embedded `dg-options` comments make the testcase self-describing about which front-end or optimization mode is under scrutiny.

## Important APIs/Data Structures
Referenced/declared APIs: `nextafterf`, `nextafter`, `nextafterl`, `nexttowardf`, `nexttoward`, `nexttowardl`, `fn`, `CHECK`, `test1`, `test2`, .... Macro surface: `CHECK`, `NEED_ERRNO`, `NEED_EXC`, `NO_LONG_DOUBLE`, `TEST`. Builtin interfaces under test include `__builtin_abort`, `__builtin_inf`, `__builtin_isinf`, `__builtin_isnan`, `__builtin_nan`, `__builtin_signbit`.

## Control Flow
The file is mostly declarative and relies on top-level declarations, initializers, or directives rather than a multi-function execution path. Execution flow uses `if` guards to drive the runtime assertion path, typically ending in `abort` or a value check when GCC miscompiles the testcase.

## Dependencies
The file has no user-visible `#include` dependency, so it primarily depends on GCC builtins, predefined macros, or plain C syntax. Harness-level dependencies come from `dg-options` ("-O2 -fno-math-errno -fno-trapping-math -fdump-tree-optimized"); `dg-add-options` (ieee); `dg-skip-if` ("not IEEE float" { "pdp11-*-*"). The testcase also depends on GCC builtin expansion rather than only library calls, which makes it sensitive to front-end folding and middle-end canonicalization. Because this is a `dg-do run` style test, it depends on the execution environment matching the target assumptions encoded in the directives.

## Integration Points
It integrates with GCC tree-dump infrastructure through `scan-tree-dump` checks, so any renamed internal pattern or missed fold will fail the test even if the program still compiles. The runtime integration point is the process exit path: miscompilation converts directly into `abort`, which is the only observable API the harness needs.

## Risks
Dump and assembly pattern checks are coupled to GCC internal naming and optimization shape, so refactors can require testcase maintenance. Runtime tests can be target-sensitive because alignment, FP model, ABI width, or profiling support may differ across ports, even when the core bug is fixed.

## Test/Build Signals
Primary harness mode: `run`. Compiler flag signal: `"-O2 -fno-math-errno -fno-trapping-math -fdump-tree-optimized"`; `ieee`. Expected-result signal: `dg-final` x2. Intermediate artifact signal: `-fdump-tree-optimized`. Runtime pass/fail signal is whether execution reaches the end without calling `abort`.
