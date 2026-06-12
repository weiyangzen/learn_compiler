# Research: sources/gcc/gcc/testsuite/gcc.dg/complex-4.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `complex-4.c`. Its primary harness contract is directive-selected compile or runtime coverage under DejaGnu. The visible executable or macro entry surface centers on foo. Inline options further shape the scenario with -O -std=gnu99.

## Important APIs/data structures
- Function-like entry points or invoked helpers: foo.
- File-scope objects or declarative anchors: i.

## Control flow
Interesting behavior is reached through foo. Visible control constructs include 1 `return`.

## Dependencies
The file is largely self-contained and depends mainly on the GCC front end plus DejaGnu harness processing.

## Integration points
`dg-options` contributes -O -std=gnu99. The path `sources/gcc/gcc/testsuite/gcc.dg/complex-4.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
The main risk is narrow regression drift: small parser, optimizer, or harness changes can invalidate the historical expectation.

## Test/build signals
Build/test signal summary: 7 source lines, 133 bytes, 1 `dg-options` markers, directive-driven gcc.dg coverage.
