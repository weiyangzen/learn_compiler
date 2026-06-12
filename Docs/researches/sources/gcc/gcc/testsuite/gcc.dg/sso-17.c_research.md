# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-17.c

## Purpose
Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Defined functions: foo, bar, main. Named aggregates union DST, struct SRC; typedefs u64. Key compiler/runtime entry points include __builtin_abort. Relevant file-scope state includes typedef unsigned long long u64.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 3 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2`.
