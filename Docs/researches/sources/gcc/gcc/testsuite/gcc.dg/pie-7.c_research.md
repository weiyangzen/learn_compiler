# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-7.c

## Purpose
Runtime sanity check for explicitly disabling PIE at both compile and link time.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `run`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fno-pie -no-pie`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `run`.
