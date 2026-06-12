# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-has-attribute.c

## Purpose
Testsuite role: `compile`. It verifies compile-time evaluation rules, C++-compat diagnostics, and dead-code elimination around `__builtin_has_attribute`.

## Important APIs/Data Structures
Uses the `A` typedef assertion macro and the runtime `assert` macro to validate `__builtin_has_attribute` without evaluating operand expressions. Defined functions: f, main. Notable data/layout artifacts: structs A; macros ATTR, A, assert. Harness directives present: dg-do, dg-options, dg-warning, dg-final.

## Control Flow
Defined functions: f, main. Control-flow keywords seen: if=2, return=1.

## Dependencies
Harness dependencies: dg-options=-O2 -Wall -Wc++-compat -fdump-tree-optimized -ftrack-macro-expansion=0.

## Integration Points
It crosses the parser, constant-expression evaluation, warning machinery, and optimizer: the compile-time typedef assertions and the final dump check must all agree.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: expression is invalid in C\\\+\\\+. Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -Wall -Wc++-compat -fdump-tree-optimized -ftrack-macro-expansion=0. Final checks: scan-tree-dump-times "abort" 0 "optimized".
