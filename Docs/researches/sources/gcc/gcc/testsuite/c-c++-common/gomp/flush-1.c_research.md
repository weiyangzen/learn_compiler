# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/flush-1.c

## Purpose
This lowering/dump verification test in GCC's `c-c++-common/gomp` suite checks `flush` parsing and, for the positive case, the fence builtins emitted in lowering. It uses `flush-1.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `flush`. Local helper/API symbols: `f1`, `f2`, `f3`, `f4`, `f5`, `foo`. DejaGnu dump checks validate lowered forms such as `{ scan-tree-dump "foo \\(6\\);\[\n\r]* __sync_synchronize \\(\\);\[\n\r]* foo \\`, `{ scan-tree-dump "foo \\(4\\);\[\n\r]* __atomic_thread_fence \\(4\\);\[\n\r]* fo`, `{ scan-tree-dump "foo \\(3\\);\[\n\r]* __atomic_thread_fence \\(3\\);\[\n\r]* fo`, and 2 more.

## Control Flow
The source primarily routes control through `f1`, `f2`, `f3`, `f4`, `f5`. The test's real control flow is the compiler pipeline: parse `flush`, then check 5 dump-based verification points.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. DejaGnu options shape the test environment: `"-fdump-tree-gimple"`. Dump-verification cases depend on the corresponding tree dump pass remaining stable enough for `scan-tree-dump` checks.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers. It specifically ties parser behavior to later lowering passes by scanning GIMPLE, ORIGINAL, OMPEXP, or optimized dumps.

## Risks
Dump-based assertions are brittle against legitimate refactors in tree formatting, helper builtin naming, or runtime entrypoint selection.

## Test/Build Signals
`dg-final` scans contribute 5 post-compile validation points. Build flags of interest: `"-fdump-tree-gimple"`.
