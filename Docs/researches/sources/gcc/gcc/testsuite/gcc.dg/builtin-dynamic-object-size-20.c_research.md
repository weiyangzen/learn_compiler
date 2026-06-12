# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-dynamic-object-size-20.c

## Purpose
Testsuite role: `run`.

## Important APIs/Data Structures
Key builtin coverage: __builtin_dynamic_object_size, __builtin_abort The test exercises dynamic-object-size modes 0. Defined functions: f, g, h, dummy, i, main. Harness directives present: dg-do, dg-options.

## Control Flow
Defined functions: f, g, h, dummy, i, main. Control-flow keywords seen: if=3, return=6.

## Dependencies
Harness dependencies: dg-options=-O1.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Main risk is backend or middle-end drift changing builtin folding, inferred sizes, or harness-visible diagnostics.

## Test/Build Signals
Primary mode: run. Key options: -O1.
