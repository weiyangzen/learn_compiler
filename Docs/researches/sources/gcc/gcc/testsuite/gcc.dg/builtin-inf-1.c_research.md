# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-inf-1.c

## Purpose
Testsuite role: `compile`. It confirms infinity-related builtins are rejected on targets that declare no infinity support.

## Important APIs/Data Structures
Key builtin coverage: __builtin_inff, __builtin_inf, __builtin_infl, __builtin_huge_valf, __builtin_huge_val, __builtin_huge_vall Harness directives present: dg-do, dg-error.

## Control Flow
Defined functions: none.

## Dependencies
Depends primarily on GCC builtin lowering and DejaGnu directive handling, with no extra headers beyond the translation unit.

## Integration Points
The file participates in the `gcc.dg` DejaGnu harness and validates a narrow builtin-related compiler path.

## Risks
The test is sensitive to exact diagnostic wording or warning selection: does not support infinity.

## Test/Build Signals
Primary mode: compile.
