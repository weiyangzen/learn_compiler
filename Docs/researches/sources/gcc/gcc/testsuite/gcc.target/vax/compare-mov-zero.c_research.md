# Research: sources/gcc/gcc/testsuite/gcc.target/vax/compare-mov-zero.c

## Purpose
This VAX code-generation test checks that `compare_mov` branches against zero with the correct polarity, rather than materializing an off-by-one compare such as `-1` or `1`. It is a narrower correctness check than the `cmpelim` tests: the focus is the compare constant chosen by instruction selection.

## Important APIs/Data Structures
The file exposes the single function `compare_mov` and relies only on DejaGnu assembler scanners. There are no custom data structures beyond plain integer locals and parameters.

## Control Flow
The function computes or forwards an integer value, branches on its sign or positivity, and either returns the value directly or returns the value plus two. That minimal control-flow shape isolates the branch condition and makes the compare constant visible in the final VAX branch mnemonic.

## Dependencies
There are no C-library dependencies. The test depends on VAX branch selection and on the directives `/* { dg-do compile } */`, `/* { dg-options "" } */`, `/* { dg-final { scan-assembler-not "\tj(geq|lss) " } } */`, `/* { dg-final { scan-assembler "\tj(gtr|leq) " } } */`.

## Integration Points
This file guards a small but important backend contract: generic signed comparisons against zero should lower into the VAX branch family without introducing a different constant compare that changes polarity or costs an extra instruction.

## Risks
The scanner accepts either branch polarity at some optimization levels, so the test is intentionally focused on which branch families are allowed rather than on a single exact basic-block layout. Backend rewrites that use a semantically equivalent but differently named branch form could require regex updates.

## Test/Build Signals
It is a compile-only test whose only acceptance criteria are the assembler regexes. The checks in the file are: /* { dg-final { scan-assembler-not "\tj(geq|lss) " } } */; /* { dg-final { scan-assembler "\tj(gtr|leq) " } } */.
