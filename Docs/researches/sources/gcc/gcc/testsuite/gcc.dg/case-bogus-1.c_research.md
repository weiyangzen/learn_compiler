# Research: sources/gcc/gcc/testsuite/gcc.dg/case-bogus-1.c

## Purpose
Checks that a floating-point `case` label is rejected as not reducing to an integer constant even when surrounded by otherwise valid labels.

## Important APIs/Data Structures
Defined functions: `foo`.

## Control Flow
The only control flow is a `switch` with one or more case labels. The parser and constant-expression checker decide whether each label is accepted, warned, or rejected before any code generation matters.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-error "21:case label does not reduce to an integer constant"`.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
These tests pin down GCC's distinction between folded constants and strict integer constant expressions. Constant-folder changes or pedantic policy shifts can easily create unintended accept/warn/error transitions.

## Test/Build Signals
Compile-only test.
