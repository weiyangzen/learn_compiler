# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-pr101832.c

## Purpose
Testsuite role: `run`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_printf The test exercises object-size modes 1. Defined functions: main. Notable data/layout artifacts: structs A, B, C, A0, B0, C0, A1, B1, and 4 more; macros expect. Harness directives present: dg-do, dg-options.

## Control Flow
Defined functions: main. Control-flow keywords seen: if=1, else=1, while=1, case=1, return=1.

## Dependencies
Includes "builtin-object-size-common.h". Harness dependencies: dg-options=-O2.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -O2.
