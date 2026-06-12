# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/fast-math-vect-pr25911.c

## Purpose
This file is a GCC testsuite fast-math vectorization regression for `fast-math-vect-pr25911.c`. DejaGnu drives it as a `compile` testcase, with the compile or run contract recorded inline through `dg-*` directives. It exercises vectorization that is only legal or profitable once relaxed floating-point semantics permit reassociation, if-conversion, widened math calls, or reduction recognition. The visible helper or entrypoint routines are bessel_Kn_scaled_small_x. Compiler-shaping options include -ffast-math.

## Important APIs/data structures
- Functions declared or defined in the file: bessel_Kn_scaled_small_x.

## Control flow
Execution pressure flows through bessel_Kn_scaled_small_x. Visible statement structure includes 1 `for`, 1 `return`.

## Dependencies
Compiler configuration dependencies are selected with -ffast-math. Otherwise the file is mostly self-contained and depends on the `gcc.dg/vect` harness plus the vectorizer and adjacent optimization passes the source pattern activates.

## Integration points
`dg-do` contributes compile. `dg-additional-options` contributes -ffast-math. The path `sources/gcc/gcc/testsuite/gcc.dg/vect/fast-math-vect-pr25911.c` participates through the standard `gcc.dg/vect` DejaGnu harness, which compiles or runs the file according to its directives.

## Risks
The main risk is regression drift in the exact historical vectorizer corner case the reduced reproducer was written to preserve.

## Test/build signals
Build/test signal summary: 15 source lines, 242 bytes, 1 `dg-do` marker(s), 1 `dg-additional-options` marker(s), vectorization regression coverage.
