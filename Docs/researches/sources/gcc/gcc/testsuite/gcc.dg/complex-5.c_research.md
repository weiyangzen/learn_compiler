# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-5.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-5.c`. Its primary harness contract is run { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux* under DejaGnu. The visible executable or macro entry surface centers on fill_stack, use_complex, USE_COMPLEX, use_stack, main, feclearexcept, and 3 more. Inline options further shape the scenario with -std=c99 -O -ffloat-store -lm.

## Important APIs/data structures
- Function-like entry points or invoked helpers: fill_stack, use_complex, USE_COMPLEX, use_stack, main, feclearexcept, and 3 more.
- Preprocessor fixtures: USE_COMPLEX.
- File-scope objects or declarative anchors: x, y, i, x7ff00000, vc, c, and 2 more.
- Attributes exercised directly: noinline.

## Control flow
Interesting behavior is reached through fill_stack, use_complex, USE_COMPLEX, use_stack, main, feclearexcept, and 3 more. Visible control constructs include 1 `if`, 2 `for`, 1 `while`.

## Dependencies
Direct includes: <fenv.h>, <stdlib.h>. Attribute syntax participates via noinline.

## Integration points
`dg-do` contributes run { target i?86-*-linux* i?86-*-gnu* x86_64-*-linux*. `dg-options` contributes -std=c99 -O -ffloat-store -lm. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-5.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Attribute parsing and propagation are involved, which makes the result sensitive to front-end semantic changes.

## Test/build signals
Build/test signal summary: 55 source lines, 1016 bytes, 1 `dg-do` markers, 1 `dg-options` markers, attribute coverage, directive-driven gcc.dg coverage.
