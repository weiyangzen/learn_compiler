# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-15.c

## Purpose
Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: foo, __attribute, main. Named aggregates struct X. Relevant file-scope state includes struct X { int *p; } REV_ENDIANNESS; struct X x.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 2 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `compile`. Key options: `-O2`.
