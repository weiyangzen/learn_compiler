# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-1.c

## Purpose
Testsuite role: `run`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_offsetof The test exercises object-size modes 0. Defined functions: test1, test2, test3, test4, test5, test6, test7, test8, and 5 more. Notable data/layout artifacts: structs A, B, S, T. Harness directives present: dg-do, dg-options, dg-additional-options.

## Control Flow
The file uses many `test*` helpers plus a final `main` driver. It exercises branches, loops, copies, and heap-vs-stack alternatives, then uses `FAIL`/`DONE` to turn any unexpected size result into an abort.

## Dependencies
Includes "builtin-object-size-common.h". Calls or references libc-style entry points such as calloc, free, malloc, memcpy, memset, strcpy, strdup, strndup. Harness dependencies: dg-options=-O2 -Wno-stringop-overread; dg-additional-options=-DSKIP_STRNDUP" { target { ! strndup.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -O2 -Wno-stringop-overread, -DSKIP_STRNDUP" { target { ! strndup.
