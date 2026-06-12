# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-6.c

## Purpose
Checks the non-default-PIE configuration by expecting `__PIE__` to stay undefined when the target does not enable PIE by default.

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
