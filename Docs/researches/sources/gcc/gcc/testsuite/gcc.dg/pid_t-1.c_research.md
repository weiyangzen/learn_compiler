# Research: sources/gcc/gcc/testsuite/gcc.dg/pid_t-1.c

## Purpose
Checks that `__builtin_fork` exposes a type compatible with the system `pid_t` declaration.

## Important APIs/Data Structures
- Key callable symbols: `pt`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `compile`-, link-, or run-oriented.

## Dependencies
- Source-level dependencies: `#include <sys/types.h>`.
- Key harness options: `-Wall`.
- Harness prerequisites: `/* { dg-require-fork "" } */`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `compile`.
