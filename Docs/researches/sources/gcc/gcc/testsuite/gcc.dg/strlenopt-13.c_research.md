# Research: sources/gcc/gcc/testsuite/gcc.dg/strlenopt-13.c

## Purpose
Checks strlen tracking across two copied source strings where replacing one suffix with another changes only part of the known-length graph. These tests exercise the strlen optimization pass and its ability to replace string routines with memcpy-like operations while preserving lengths.

## Important APIs/Data Structures
Local helpers/functions under test: `fn1`, `main`. Headers used directly in the file: `strlenopt.h`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: the harness compiles and runs the file, and success is determined by returning normally while any mismatch calls `abort`/`__builtin_abort` or intentionally triggers a protected failure path. `main` drives the scenario directly, usually by preparing small inputs, invoking one or more helpers, and checking postconditions. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
Source-level dependencies are limited to `strlenopt.h`. Target gating matters: /* { dg-final { scan-tree-dump-times "memcpy \\(" 7 "strlen1" { target { ! no_alignment_constraints } } } } */ /* { dg-final { scan-tree-dump-times "memcpy \\(" 6 "strlen1" { target { no_alignment_constraints } } } } */ /* { dg-final { scan-tree-dump-times "  _\[0-9\]* = strlen \\(\[^\n\r\]*;\[\n\r\]*  l.0. = " 1 "strlen1" { target { ! no_alignment_constraints } } } } */ The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fdump-tree-strlen" } */

## Integration Points
Primary integration point: the `strlen` pass, plus builtin folding of `strcpy`, `strcat`, `strchr`, `memcpy`, and sometimes `stpcpy`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Runtime checks are minimal and focused, so a failure usually identifies a precise regression but not necessarily the pass that introduced it.

## Test/Build Signals
Key directives: /* { dg-do run } */ /* { dg-options "-O2 -fdump-tree-strlen" } */ /* { dg-final { scan-tree-dump-times "strlen \\(" 4 "strlen1" } } */ /* { dg-final { scan-tree-dump-times "memcpy \\(" 7 "strlen1" { target { ! no_alignment_constraints } } } } */ /* { dg-final { scan-tree-dump-times "memcpy \\(" 6 "strlen1" { target { no_alignment_constraints } } } } */ /* { dg-final { scan-tree-dump-times "strcpy \\(" 0 "strlen1" } } */ Runtime success is encoded as the absence of abort calls after the helper sequence runs.
