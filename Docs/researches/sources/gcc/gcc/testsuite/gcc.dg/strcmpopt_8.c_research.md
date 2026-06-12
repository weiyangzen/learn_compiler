# Research: sources/gcc/gcc/testsuite/gcc.dg/strcmpopt_8.c

## Purpose
Compile-time fold test for `strncmp` with nonconstant bounds that nevertheless evaluate to known values through `ident`. These tests target string-compare folding and lowering in front-end and middle-end passes, especially around known lengths and constant data.

## Important APIs/Data Structures
Local helpers/functions under test: `test_literal`, `test_cst_array`. Key macros or compile-time helpers: `SIZE_MAX`, `S123`, `S1234`, `T`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. { dg-options "-O1 -Wall -fdump-tree-forwprop1" } */

## Integration Points
Primary integration point: builtin string folding in the front end and tree optimization passes (`lower`, `strlen`, `forwprop`, or final optimized GIMPLE depending on the file). Builtin-facing touchpoints include `__builtin_strncmp`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: { dg-do compile } { dg-options "-O1 -Wall -fdump-tree-forwprop1" } */ /* { dg-final { scan-tree-dump-not "strcmp" "forwprop1" } } { dg-final { scan-tree-dump-not "strncmp" "forwprop1" } } { dg-final { scan-tree-dump-not "failure_on_line_" "forwprop1" } } */
