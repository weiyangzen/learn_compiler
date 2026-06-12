# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-22.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size The test exercises object-size modes 1, 2, 3. Defined functions: facx, fa0c0. Notable data/layout artifacts: structs ACX, A0C0; typedefs size_t; macros ASSERT, bos0, bos1, bos2, bos3. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: facx, fa0c0. Control-flow keywords seen: if=1, for=1.

## Dependencies
Harness dependencies: dg-options=-O -Wall -fdump-tree-optimized.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O -Wall -fdump-tree-optimized. Final checks: scan-tree-dump-not "fail" "optimized".
