# Research: sources/gcc/gcc/testsuite/gcc.dg/dg-test-1.c

## Purpose
Test relative line number specification extensions over what DejaGNU supports.

## Important APIs/Data Structures
- Functions/helpers: foo, bar, baz

## Control Flow
No runtime path. The translation unit is compiled solely so DejaGnu can match the expected warnings/errors/messages attached to specific declarations or expressions.

## Dependencies
- DejaGnu mode: compile }.
- Compiler options: -Wunused-parameter.

## Integration Points
- Exercises generic GCC testsuite harness behavior or diagnostic formatting outside the DFP-specific subtree.

## Risks
- Diagnostic-text or diagnostic-location drift can fail the test even when the compiler still rejects or accepts the construct correctly.
- Because many files encode standards-mode behavior, a change in feature gating can silently flip an expected warning into an error or vice versa.

## Test/Build Signals
- Harness action: compile }.
- Active options: -Wunused-parameter.
- Diagnostics encoded in source: 4 expected error annotation(s), 6 expected warning annotation(s).
