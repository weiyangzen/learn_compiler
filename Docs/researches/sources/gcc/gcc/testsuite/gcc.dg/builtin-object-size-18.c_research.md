# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-18.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin___stpncpy_chk, __builtin_object_size The test exercises object-size modes 2. Defined functions: foo. Notable data/layout artifacts: typedefs size_t. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: foo. Control-flow keywords seen: return=3.

## Dependencies
Harness dependencies: dg-options=-O2 -fdump-tree-optimized.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -fdump-tree-optimized. Final checks: scan-tree-dump-not "return 64;" "optimized".
