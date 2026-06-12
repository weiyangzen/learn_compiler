# Research: sources/gcc/gcc/testsuite/c-c++-common/modref-dse.c

## Purpose
This optimization regression checks dead-store elimination informed by mod/ref analysis, using a narrow program shape whose generated code or runtime behavior exposes whether GCC drops the right stores.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `wrapper`, `xfn`, `wrapped`, `dind`.
- User-defined types and data shapes: `struct foo`.
- Global state/declarations that carry the test condition: `struct foo *p = &x`.

## Control Flow
The source is split across 4 functions (wrapper, xfn, wrapped, dind), each modeling a separate test case or helper path. The test uses 4 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-O2 -fdump-tree-dse2-details`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.
- Post-build inspection hooks scan generated artifacts using directives such as `scan-tree-dump-not`.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile`.
- Pinned build flags: `-O2 -fdump-tree-dse2-details`.
- Artifact validation uses scan directives: `scan-tree-dump-not`.
