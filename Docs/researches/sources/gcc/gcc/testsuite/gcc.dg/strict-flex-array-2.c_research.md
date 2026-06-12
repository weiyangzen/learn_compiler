# Research: sources/gcc/gcc/testsuite/gcc.dg/strict-flex-array-2.c

## Purpose
Runtime test showing `strict_flex_array` attributes override `-fstrict-flex-arrays=3` when computing object sizes.

## Important APIs/Data Structures
Local helpers/functions under test: `__attribute__`, `main`. Headers used directly in the file: `stdio.h`. Key macros or compile-time helpers: `expect`. Important data structures/types: `trailing_array_1`, `trailing_array_2`, `trailing_array_3`, `trailing_array_4`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions.

## Dependencies
Source-level dependencies are limited to `stdio.h`. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fstrict-flex-arrays=3" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file. Builtin-facing touchpoints include `__builtin_abort`, `__builtin_object_size`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fstrict-flex-arrays=3" } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
