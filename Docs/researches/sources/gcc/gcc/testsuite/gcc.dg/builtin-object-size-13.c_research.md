# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-13.c

## Purpose
Testsuite role: `run`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_offsetof The test exercises object-size modes 0, 1, 2, 3. Defined functions: main. Notable data/layout artifacts: structs C, D, G, H; unions A, B, E, F; macros T, TS, TA, TF. Harness directives present: dg-do, dg-options.

## Control Flow
Defined functions: main. Control-flow keywords seen: if=4.

## Dependencies
Includes "builtin-object-size-common.h". Calls or references libc-style entry points such as free, malloc. Harness dependencies: dg-options=-O2.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -O2.
