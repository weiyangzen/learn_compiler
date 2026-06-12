# Research: sources/gcc/gcc/testsuite/gcc.dg/stmt-expr-label-1.c

## Purpose
Enumerates goto/label placements to verify GCC rejects jumps that enter statement-expression scopes while allowing legal exits and local jumps. These tests target GNU statement-expression parsing, diagnostics, and corner cases around labels and hashing.

## Important APIs/Data Structures
Local helpers/functions under test: `f0`, `fa0`, `f1`, `fa1`, `f2`, `fa2`, `f3`, `fa3`, ....

## Control Flow
Execution path: this is compile-only; success is determined by diagnostics and/or dump inspection rather than runtime output. The file is mostly an exhaustive matrix: each tiny function encodes one legal or illegal jump shape so the parser and semantic analysis visit many label-placement paths.

## Dependencies
There are no project-local includes here; the file depends mostly on builtins, the C runtime, and testsuite directives. The compiler-option contract is explicit in the file, e.g. /* { dg-options "" } */

## Integration Points
Primary integration point: GNU C parsing/semantics for statement expressions, plus optimizer hashing in the ICE regression.

## Risks
This test is brittle by design: it assumes a narrow optimizer or diagnostic shape and can fail after legitimate pass refactoring even when generated code is still correct. Portability risk is explicit because many expectations depend on target features, endianness, pointer size, alignment rules, or backend-specific frame layout. Because the file compresses many cases onto single lines, editing it is error-prone and diagnostic locations can shift easily.

## Test/Build Signals
Key directives: /* { dg-do compile } */ /* { dg-options "" } */
