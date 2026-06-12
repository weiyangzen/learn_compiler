# Research: sources/gcc/gcc/testsuite/gcc.dg/pr96708-positive.c

## Purpose
This runtime testcase isolates a historical GCC edge case in optimized, builtin folding/expansion.

It keeps runtime logic minimal and turns semantic mismatches into an immediate failing exit, making optimizer or code-generation regressions visible to the harness.

## Important APIs/Data Structures
- Defined functions: `main`.
- There are no elaborate user-defined data structures; the testcase mostly moves through scalars, pointers, and direct expressions crafted to trigger one compiler behavior.
- The main GCC-facing API surface is builtins `__builtin_abort`; attributes `noinline`.

## Control Flow
- The translation unit exposes 1 function definition(s): `main`.
- Control flow is centered on 1 conditional branch(es), 4 ternary expression(s).
- Runtime validation is fail-fast: any semantic mismatch terminates via `abort` or `__builtin_abort`.

## Dependencies
- Preprocessor dependencies: `<stdbool.h>`.
- GCC-specific dependencies include GCC builtins such as `__builtin_abort`; attributes like `noinline`.
- No strong architecture dependency is encoded in the source body; any portability limits come from the harness directives.

## Integration Points
- It integrates with the GCC testsuite as a runtime regression: the harness must compile, execute, and observe a clean exit status.
- Dump and scan directives connect the source to a specific GCC pass artifact, so the testcase participates in post-compile textual verification as well as compilation itself.
- The file is intentionally minimal so one compiler subsystem can be exercised without broader runtime scaffolding.

## Risks
- Dump/scan expectations are brittle; harmless pretty-print or pass-structure changes can invalidate the textual match even when GCC behavior is still correct.
- Builtin-focused checks can shift when GCC folds, expands, or warns about the builtin differently under new optimization or target conditions.
- Runtime variants fail by aborting immediately, which minimizes noise but also limits post-failure diagnostic detail.

## Test/Build Signals
- Harness directives captured from the file:
  - `/* { dg-do run } */`
  - `/* { dg-options "-O -fdump-tree-optimized" } */`
  - `/* { dg-final { scan-tree-dump-times "return 0;" 3 "optimized" } } */`
  - `/* { dg-final { scan-tree-dump-times "return 1;" 2 "optimized" } } */`
  - `/* { dg-final { scan-tree-dump-not { "MAX_EXPR" } "optimized" } } */`
  - `/* { dg-final { scan-tree-dump-not { "MIN_EXPR" } "optimized" } } */`
