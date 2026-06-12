# Research: sources/gcc/gcc/testsuite/gcc.dg/strcmpopt_4.c

## Purpose
Checks repeated `strcmp` of a known struct-member array can be strength-reduced even inside loops for parameter and global-object cases. These tests target string-compare folding and lowering in front-end and middle-end passes, especially around known lengths and constant data.

## Important APIs/Data Structures
Local helpers/functions under test: `f_param`, `f_object`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fdump-tree-strlen" } */

## Integration Points
Primary integration point: builtin string folding in the front end and tree optimization passes (`lower`, `strlen`, `forwprop`, or final optimized GIMPLE depending on the file). Builtin-facing touchpoints include `__builtin_strcmp`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O2 -fdump-tree-strlen" } */ /* { dg-final { scan-tree-dump-times "cmp_eq \\(" 2 "strlen1" } } */
