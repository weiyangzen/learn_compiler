# Research: sources/gcc/gcc/testsuite/gcc.dg/pie-link.c

## Purpose
Link-only test that a PIE link succeeds when both `-fpie` and `-pie` are supplied.

## Important APIs/Data Structures
- Key callable symbols: `main`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `link`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fpie -pie`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `link`.
