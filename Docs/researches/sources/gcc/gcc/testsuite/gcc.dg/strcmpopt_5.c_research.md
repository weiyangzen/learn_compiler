# Research: sources/gcc/gcc/testsuite/gcc.dg/strcmpopt_5.c

## Purpose
Checks expand-time folding removes builtin `strcmp`/`strncmp`/`memcmp` calls for short constant-width comparisons. These tests target string-compare folding and lowering in front-end and middle-end passes, especially around known lengths and constant data.

## Important APIs/Data Structures
Local helpers/functions under test: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `main`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fdump-rtl-expand" } */

## Integration Points
Primary integration point: builtin string folding in the front end and tree optimization passes (`lower`, `strlen`, `forwprop`, or final optimized GIMPLE depending on the file). Builtin-facing touchpoints include `__builtin_abort`, `__builtin_memcmp`, `__builtin_strcmp`, `__builtin_strncmp`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fdump-rtl-expand" } */ /* { dg-final { scan-rtl-dump-times "__builtin_strcmp" 0 "expand" } } */ /* { dg-final { scan-rtl-dump-times "__builtin_strncmp" 0 "expand" } } */ /* { dg-final { scan-rtl-dump-times "__builtin_memcmp" 0 "expand" } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
