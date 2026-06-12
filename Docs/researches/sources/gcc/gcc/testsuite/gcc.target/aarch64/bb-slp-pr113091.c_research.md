# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/bb-slp-pr113091.c

## Purpose
This is an SLP vectorization regression for PR113091. It checks that a basic block consisting of eight elementwise byte subtractions into an `unsigned[8]` temporary is recognized as an SLP vectorization opportunity.

## Important APIs/Data Structures
The visible APIs are `foo(char *a, char *b)` and the external `test(unsigned array[8])`. The important data structure is the fixed-size local array that gives the vectorizer a packed statement group. Locally visible functions: `foo`.

## Control Flow
`foo` fills `array[0..7]` with pairwise byte differences and then passes the array to `test`. The `dg-final` scan checks the SLP dump for one successful message that the basic block will be vectorized.

## Dependencies
Dependencies are `-fdump-tree-slp-details -ftree-slp-vectorize` and the AArch64 backend used for the target-specific tests in this directory.

## Integration Points
It integrates with the tree SLP vectorizer rather than the loop vectorizer, guarding a specific basic-block pattern that previously regressed.

## Risks
Dump-message tests are sensitive to wording changes or to shifts in profitability heuristics that still produce valid code.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-additional-options "-O3 -fdump-tree-slp-details -ftree-slp-vectorize" } */`. Assembler/dump checks: `/* { dg-final { scan-tree-dump-times "Basic block will be vectorized using SLP" 1 "slp2" } } */`.
