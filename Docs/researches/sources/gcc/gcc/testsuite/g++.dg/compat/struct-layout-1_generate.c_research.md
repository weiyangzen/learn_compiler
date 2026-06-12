# Research: sources/gcc/gcc/testsuite/g++.dg/compat/struct-layout-1_generate.c

## Purpose
This file contributes GCC testsuite coverage for ABI compatibility and calling-convention stability. It belongs to the `struct-layout-1_generate` testcase family and is exercised as a support-unit coverage unit rather than as production library code. The top-of-file comments frame the case around `Structure layout test generator. Copyright (C) 2004-2020 Free Software Foundation, Inc. Contributed by Jakub Jelinek <jakub@redhat.com>. This file is part of GC`.

## Important APIs/data structures
- Defined routines: switchfiles, getrandll, generated, output_FNB, subvalues, iterative_hash, and 11 more.
- Declared routine surface: memcpy, sprintf, fputs, exit, fprintf, fflush, and 12 more.
- Key types and data carriers: types, entry, TYPE, ETYPE, FEATURE, hashval_t.
- Preprocessor fixtures: COMPAT_PRLL, NDG_OPTIONS, NTYPES1, NTYPES2, NVTYPES2, NATYPES2, and 6 more.

## Control flow
Execution starts from switchfiles, getrandll, generated, output_FNB, subvalues, iterative_hash, and 11 more when the harness compiles, runs, or imports this file. Visible control constructs include 14 switch, 121 if, 32 for, 12 while, 32 return. The generator builds large tables of candidate field types and formatting templates, then emits deterministic randomized layout tests that downstream compat cases compile and compare.

## Dependencies
Direct includes: <limits.h>, <stdio.h>, <stdlib.h>, <string.h>, <stddef.h>, "../../gcc.dg/compat/generate-random.h". Forward or external APIs referenced in this file: memcpy, sprintf, fputs, exit, fprintf, fflush, and 12 more. Library/runtime calls visible in the source: abort, exit, fprintf, malloc, memcpy, memset, and 2 more.

## Integration points
The test contract is encoded inline in `struct-layout-1_generate.c` through `dg-*` directives, expected diagnostics, or runtime exit behavior.

## Risks
ABI-focused cases can fail silently when layout or calling-convention drift happens on only some targets, making cross-target coverage important.

## Test/build signals
Build/test signals visible in the file: 1745 source lines, 6 dg-options markers, 17 function bodies.
