# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-access-4.c

## Purpose
This very small compile-only regression test checks that an invalid redeclaration of a function with an `access` attribute yields an ordinary conflicting-types diagnostic instead of crashing GCC.

## Important APIs/Data Structures
- `One declaration of `f` carrying `access (read_only, 2)`.`
- `A conflicting definition `void f (int a)` expected to trigger a type conflict error.`

## Control Flow
The file first declares `f` with an attributed pointer parameter position, then defines `f` with the wrong type. Successful testing means GCC reports the conflict cleanly.

## Dependencies
Important harness options: `dg-options "-Wall" `.

## Integration Points
It covers declaration merging and error recovery in the presence of `access` metadata. The opening source comment frames the testcase as: PR middle-end/97861 - ICE on an invalid redeclaration of a function with attribute access { dg-do compile } { dg-options "-Wall" }.

## Risks
Because the source is tiny, any failure usually indicates a real front-end robustness regression rather than a semantic ambiguity.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 1 expected error annotation(s).
