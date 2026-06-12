# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail32.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail32.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `foo`, `bar`, `baz`.
- User-defined types and data shapes: `struct S`.

## Control Flow
The source is split across 3 functions (foo, bar, baz), each modeling a separate test case or helper path. The test uses 3 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-O2`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile { target musttail`.
- Pinned build flags: `-O2`.
