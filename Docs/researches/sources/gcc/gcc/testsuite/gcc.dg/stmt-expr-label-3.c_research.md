# Research: sources/gcc/gcc/testsuite/gcc.dg/stmt-expr-label-3.c

## Purpose
Regression test for the specific jump-into-statement-expression bug pattern involving a ternary expression and a later goto. These tests target GNU statement-expression parsing, diagnostics, and corner cases around labels and hashing.

## Important APIs/Data Structures
Local helpers/functions under test: `f`.

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "-O2" } */

## Integration Points
Primary integration point: GNU C parsing/semantics for statement expressions, plus optimizer hashing in the ICE regression.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "-O2" } */
