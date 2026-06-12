# Research: sources/gcc/gcc/testsuite/gcc.dg/pg-override.c

## Purpose
Companion to `pg.c` that checks `no_instrument_function` suppression under the same profile-instrumentation setup.

## Important APIs/Data Structures
- Key callable symbols: `foobar`, `func`, `func2`.

## Control Flow
The source body is intentionally tiny. The real signal comes from predefined macros, assembler output, link success, or a trivial `main`, depending on whether the test is `compile`-, link-, or run-oriented.

## Dependencies
- Key harness options: `-fprofile`.

## Integration Points
- Integration point: target-specific predefined macros, profile instrumentation hooks, linker mode selection, or builtin type compatibility.
- The DejaGNU `dg-final` actions add a second integration layer by scanning assembler, SARIF, HTML, or saved temporary files after compilation.

## Risks
- The file is small, but its contract is still bound to the DejaGNU harness and the exact front-end behavior it encodes.

## Test/Build Signals
- Harness mode: `compile`.
- Post-build checks: `/* { dg-final { scan-assembler-not "mcount" } } */`.
