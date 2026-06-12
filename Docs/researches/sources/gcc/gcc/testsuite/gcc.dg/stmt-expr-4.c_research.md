# Research: sources/gcc/gcc/testsuite/gcc.dg/stmt-expr-4.c

## Purpose
Regression test for an internal compiler error triggered by a nested statement expression inside a union-based qualifier cast. These tests target GNU statement-expression parsing, diagnostics, and corner cases around labels and hashing.

## Important APIs/Data Structures
Important data structures/types: `tree_string`, `tree_node`.

## Control Flow
Execution path: the file relies on compile-time acceptance and the absence of internal compiler failures.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2 -std=gnu99" } */

## Integration Points
Primary integration point: GNU C parsing/semantics for statement expressions, plus optimizer hashing in the ICE regression.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct.

## Test/Build Signals
Key directives: /* { dg-options "-O2 -std=gnu99" } */
