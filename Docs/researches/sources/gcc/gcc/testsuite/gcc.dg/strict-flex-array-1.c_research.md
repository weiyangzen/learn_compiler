# Research: sources/gcc/gcc/testsuite/gcc.dg/strict-flex-array-1.c

## Purpose
Negative test for invalid placements and arguments of the `strict_flex_array` attribute.

## Important APIs/Data Structures
Important data structures/types: `trailing`, `trailing_1`, `trailing_array_2`, `trailing_array_3`.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: the compiler subsystem named by the DG options and expected diagnostics in this file.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O2" } */
