# Research: sources/gcc/gcc/testsuite/c-c++-common/musttail1.c

## Purpose
This regression test targets `[[gnu::musttail]]` semantics in `musttail1.c`, checking whether GCC accepts, rejects, or lowers a tail call under the calling-convention, type, and control-flow constraints encoded in the file.

## Important APIs/Data Structures
- Functions under test or used as harness entry points: `callee`, `caller`.

## Control Flow
The source is split across 2 functions (callee, caller), each modeling a separate test case or helper path. The test uses 2 explicit `return` statement(s), often as the final observable behavior checked by codegen or diagnostics.

## Dependencies
- Compilation flags pinned by the test: `-fdelayed-branch`.

## Integration Points
- The file is integrated through the DejaGnu/GCC testsuite harness: inline `dg-*` directives define whether the harness compiles or runs it, what options apply, and what outputs or diagnostics count as success.

## Risks
- The main risk is overfitting to a very small reproducer: it protects one compiler behavior well, but adjacent cases may still regress unnoticed.

## Test/Build Signals
- Primary harness action: `compile { target { musttail && { c || c++11`.
- Pinned build flags: `-fdelayed-branch`.
