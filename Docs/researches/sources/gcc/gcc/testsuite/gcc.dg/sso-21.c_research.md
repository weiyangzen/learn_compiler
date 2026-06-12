# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-21.c

## Purpose
PR debug/113777. Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Named aggregates struct __attribute__; typedefs hbool. Relevant file-scope state includes typedef short __attribute__((__hardbool__)) hbool.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `compile`. Key options: `-g`.
