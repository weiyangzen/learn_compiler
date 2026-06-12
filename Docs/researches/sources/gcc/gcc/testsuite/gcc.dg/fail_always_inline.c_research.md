# Research: sources/gcc/gcc/testsuite/gcc.dg/fail_always_inline.c

## Purpose
This file is a GCC `gcc.dg` regression test for always_inline diagnostics. It validates behavior at compile time rather than through a large standalone program.

## Important APIs/Data Structures
- Function `__attribute__()` is a direct compilation or runtime probe.

## Control Flow
The file defines focused helper routines that are compiled or analyzed directly by the DejaGnu harness. Compilation is expected to surface specific diagnostics at marked source locations, so control flow is secondary to token placement.

## Dependencies
- Depends primarily on the DejaGnu `gcc.dg` harness and the compiler front end handling this translation unit.

## Integration Points
- Integrated through the `gcc.dg` DejaGnu harness, which interprets embedded `dg-*` comments as the test contract.

## Risks
- Diagnostic wording and type pretty-printing are brittle; legitimate message reformatting can break the test without a semantic regression.
- Target-specific attributes and layout assumptions make the test sensitive to ABI details and unsupported back ends.

## Test/Build Signals
- Harness directives present: `dg-do`, `dg-add-options`, `dg-warning`.
