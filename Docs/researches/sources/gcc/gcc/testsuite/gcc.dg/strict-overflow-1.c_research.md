# Research: sources/gcc/gcc/testsuite/gcc.dg/strict-overflow-1.c

## Purpose
Confirms strict-overflow assumptions let GCC simplify a relational expression by algebraically cancelling a subtraction.

## Important APIs/Data Structures
Local helpers/functions under test: `foo`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-fstrict-overflow -O2 -fdump-tree-optimized" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-fstrict-overflow -O2 -fdump-tree-optimized" } */ /* { dg-final { scan-tree-dump-not "-\[ \]*5" "optimized" } } */
