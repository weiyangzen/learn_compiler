# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/builtin-free.c

## Purpose
Verifies elimination of a redundant `free` after a guarded `malloc`/`free` sequence when the pointer is reset to null.

## Important APIs/Data Structures
- Builtins referenced directly: `__builtin_free`, `__builtin_malloc`.

## Control Flow
The function allocates, conditionally uses and frees the pointer, nulls it out, and then unconditionally frees it again. After DCE and builtin reasoning, only the meaningful `free` along the non-null path should remain.

## Dependencies
- This file is mostly self-contained and relies on GCC builtin knowledge plus DejaGnu directives rather than project-local libraries.
- Semantic dependencies include GCC builtin handling for `__builtin_free`, `__builtin_malloc`.
- Pass dependencies are encoded in the requested options/dumps, e.g. { dg-options "-O2 -fdump-tree-optimized" }.

## Integration Points
- Integrates directly with the GCC testsuite harness through `dg-do`, `dg-options`, and one or more `scan-tree-dump*` checks on a specific optimization pass output.

## Risks
- The file is small, so the practical risk is mostly that future optimizer rewrites change dump spelling or prove slightly different facts than the regexp expects.

## Test/Build Signals
- Harness directives: { dg-do compile } | { dg-options "-O2 -fdump-tree-optimized" }.
- Primary verification signals: { dg-final { scan-tree-dump-times "free" 1 "optimized" } }.
