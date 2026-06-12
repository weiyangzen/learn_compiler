# Research: sources/gcc/gcc/testsuite/gcc.dg/sso-19.c

## Purpose
PR c/104822. Exercises scalar_storage_order attribute semantics, diagnostics, and layout-sensitive code generation.

## Important APIs/Data Structures
Named aggregates struct Sb, struct Sl. Headers pulled in: stddef.h. Relevant file-scope state includes struct Sb *pb = nullptr; struct Sl *pl = nullptr.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result.

## Dependencies
Direct textual dependencies are stddef.h.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
Reverse storage-order support is brittle because type compatibility, address-taking rules, and byte layout all need to agree across passes.

## Test/Build Signals
dg-do expects `compile`. Key options: `-std=c23`. Observed test signals include `dg-bogus`.
