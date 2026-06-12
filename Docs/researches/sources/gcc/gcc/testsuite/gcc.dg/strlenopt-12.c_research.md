# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-12.c

## Purpose
Runtime-checks that post-`strcpy`/`strcat` length queries use the updated known lengths without changing returned destination pointers. These tests exercise the strlen optimization pass and its ability to replace string routines with memcpy-like operations while preserving lengths.

## Important APIs/Data Structures
Local helpers/functions under test: `fn1`, `fn2`, `fn3`, `fn4`, `fn5`, `fn6`, `main`. Headers used directly in the file: `strlenopt.h`.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions.

## Dependencies
Source-level dependencies are limited to `strlenopt.h`. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: the `strlen` pass, plus builtin folding of `strcpy`, `strcat`, `strchr`, `memcpy`, and sometimes `stpcpy`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2" } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
