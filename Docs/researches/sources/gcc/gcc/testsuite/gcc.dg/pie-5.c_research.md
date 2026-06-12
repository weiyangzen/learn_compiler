# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-5.c

## Purpose
Checks the toolchain-default PIE configuration by expecting both `__PIC__` and `__PIE__` when the target has PIE enabled by default.

## Important APIs/Data Structures
- This file relies on small declarations, directives, and helper symbols rather than a large API surface.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `compile`-, link-, or run-oriented.

## Dependencies
- Key harness options: `/* { dg-options "" } */`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `compile`.
