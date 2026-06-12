# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alias-4.c

## Purpose
This compile-only regression test makes sure GCC does not ICE on an invalid `alias` attribute applied to a typedef. The correct behavior is to warn that the attribute is ignored.

## Important APIs/Data Structures
- `A typedef declaration `typedef int i __attribute__((alias("j")));`.`
- `One `dg-warning` asserting the alias attribute is ignored in this invalid context.`

## Control Flow
The whole test is one typedef declaration. Compilation passes only if the compiler emits the expected warning instead of crashing.

## Dependencies
Important harness options: `dg-options "" `.

## Integration Points
It targets attribute-context validation for type declarations. The opening source comment frames the testcase as: ICE on invalid alias attribute: PR 35434..

## Risks
Invalid attribute contexts are classic ICE territory, so the file is a robustness test more than a semantic one.

## Test/Build Signals
The primary harness mode is `dg-do compile `. Diagnostic matching is part of the pass condition via 1 expected warning annotation(s).
