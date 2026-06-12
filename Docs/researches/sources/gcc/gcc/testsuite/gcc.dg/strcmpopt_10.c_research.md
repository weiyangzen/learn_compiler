# Research: sources/gcc/gcc/testsuite/gcc.dg/strcmpopt_10.c

## Purpose
Checks that `strncmp` equalities are not deleted merely because a trailing array member type is small when the enclosing storage could be larger. These tests target string-compare folding and lowering in front-end and middle-end passes, especially around known lengths and constant data.

## Important APIs/Data Structures
Local helpers/functions under test: `f1_arr`, `f1_ptr`, `f1_struct`, `f1_memptr`, `f2_arr`, `f2_ptr`, `f2_struct`, `f2_memptr`. Important data structures/types: `A1`, `A2`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. { dg-options "-O2 -Wall -Wextra -Wno-stringop-overread -fdump-tree-optimized" } */

## Integration Points
Primary integration point: builtin string folding in the front end and tree optimization passes (`lower`, `strlen`, `forwprop`, or final optimized GIMPLE depending on the file). Builtin-facing touchpoints include `__builtin_strncmp`.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: { dg-do compile } { dg-options "-O2 -Wall -Wextra -Wno-stringop-overread -fdump-tree-optimized" } */ /* { dg-final { scan-tree-dump-times "array_test" 2 "optimized" } } { dg-final { scan-tree-dump-times "pointer_test" 2 "optimized" } } { dg-final { scan-tree-dump-times "struct_test" 2 "optimized" } } { dg-final { scan-tree-dump-times "memptr_test" 2 "optimized" } } */
