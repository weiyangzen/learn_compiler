# Research: sources/gcc/gcc/testsuite/gcc.dg/char-compare.c

## Purpose
Regression test for comparing an `unsigned char` field against integer constants, ensuring optimization does not mis-handle the promoted values.

## Important APIs/Data Structures
Defined functions: `fn`. Declared data types: `fbs`. External contracts used by the test: `void abort(void)`.

## Control Flow
`main` calls `fn` on a struct initialized with `255`. `fn` contains a conjunction that should be recognized as false for the stored unsigned byte; any miscompiled promotion logic trips `abort`.

## Dependencies
Primary DejaGnu controls: `dg-do run, dg-options "-O2"`.

## Integration Points
Integrates with RTL and tree optimizers that reason about promoted unsigned bytes. The single `abort` call is the runtime signal when that reasoning goes wrong.

## Risks
A backend that mishandles zero/sign extension of narrow fields can silently miscompile this pattern, so the risk is a true runtime correctness bug rather than only a warning mismatch.

## Test/Build Signals
Runs as an executable test. Key options: `dg-options "-O2"`.
