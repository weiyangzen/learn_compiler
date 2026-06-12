# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-3.c

## Purpose
This compile-only regression test makes sure malformed `access` mode expressions do not ICE the compiler. It also verifies that copying a valid `access` attribute remains accepted.

## Important APIs/Data Structures
- `Macro `A(...)` for compact `access` attribute declarations.`
- `Invalid mode expressions using strings, integers, and floating literals.`
- `One valid declaration `f6` and `__attribute__((copy(f6)))` on `f7` as a non-regression check.`

## Control Flow
The first set of declarations feeds non-identifier forms into the mode position and expects diagnostics that explain the mode is not a valid identifier. The final pair declares a correct `access(read_only, 1, 2)` attribute and copies it to another declaration to prove the valid path still works.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It targets the attribute parser's resilience to malformed syntax and the attribute-copying machinery used during declaration merging. The opening source comment frames the testcase as: PR middle-end/97879 - ICE on invalid mode in attribute access { dg-do compile } { dg-options "-Wall" }.

## Risks
ICE regressions usually come from unexpected AST shapes. This file is intentionally adversarial and can break when parser recovery changes.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 5 expected error annotation(s).
