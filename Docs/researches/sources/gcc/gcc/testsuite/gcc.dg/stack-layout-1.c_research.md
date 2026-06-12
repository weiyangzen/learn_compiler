# Research: sources/gcc/gcc/testsuite/gcc.dg/stack-layout-1.c

## Purpose
Checks that two non-overlapping scoped aggregates can share one stack partition in RTL expansion. These tests validate how GCC lays out stack slots in RTL expansion and prologue allocation, especially for scoped temporaries and large/aligned locals.

## Important APIs/Data Structures
Local helpers/functions under test: `foo`. Important data structures/types: `A`, `U`. The test also treats dump/assembler patterns as an API boundary for the compiler pass under inspection.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. After compilation, `dg-final` directives inspect tree dumps, RTL dumps, assembler, or stack-usage files to confirm the intended transformation occurred or did not occur.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -fno-strict-aliasing -fdump-rtl-expand" } */

## Integration Points
Primary integration point: RTL expansion and prologue frame allocation.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O2 -fno-strict-aliasing -fdump-rtl-expand" } */ /* { dg-final { scan-rtl-dump-times "Partition" 1 "expand" } } */
