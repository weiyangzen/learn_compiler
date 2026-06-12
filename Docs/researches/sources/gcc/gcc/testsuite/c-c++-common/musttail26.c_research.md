# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail26.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail26.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `bar`, `baz`, `qux`.
- Global state/declarations that carry the test condition: `int v, w[10]`.

## Control Flow
The source is split across 3 functions (bar, baz, qux), each modeling a separate test case or helper path. Conditional branches appear 2 time(s), typically to steer into the bug-triggering path or to create a specific tail-call, sanitizer, or optimizer-visible shape. The test uses 5 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-O2 -fdump-tree-optimized`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-tree-dump-not`, `scan-tree-dump-times`.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile { target musttail`.
- Pinned build flags: `-O2 -fdump-tree-optimized`.
- Artifact validation uses scan directives: `scan-tree-dump-not`, `scan-tree-dump-times`.
