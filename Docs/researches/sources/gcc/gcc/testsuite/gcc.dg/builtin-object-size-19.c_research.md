# Research: sources/gcc/gcc/testsuite/gcc.dg/builtin-object-size-19.c

## Purpose
Testsuite role: `compile`. It is part of GCC's object-size builtin regression suite.

## Important APIs/Data Structures
Key builtin coverage: __builtin_object_size, __builtin_malloc, __builtin_calloc The test exercises object-size modes 0, 1, 2, 3. Defined functions: test_alloc_ptr, call_alloc, call_malloc, call_calloc, test_builtin_ptr. Notable data/layout artifacts: typedefs size_t; macros ATTR, CONCAT, CAT, FAILNAME, FAIL, ELIM, T. Harness directives present: dg-do, dg-options, dg-final.

## Control Flow
Defined functions: test_alloc_ptr, call_alloc, call_malloc, call_calloc, test_builtin_ptr. Control-flow keywords seen: if=1, else=1, for=1, while=2, return=3.

## Dependencies
Harness dependencies: dg-options=-O2 -fdump-tree-optimized.

## Integration Points
The file plugs into GCC's builtin object-size validation path and, depending on directives, checks either runtime semantics or specific tree-dump/assembler transformations in the middle end.

## Risks
Dump- or assembler-based checks are fragile against harmless optimization pipeline wording changes.

## Test/Build Signals
Primary mode: compile. Key options: -O2 -fdump-tree-optimized. Final checks: scan-tree-dump-not "not_eliminated" "optimized".
