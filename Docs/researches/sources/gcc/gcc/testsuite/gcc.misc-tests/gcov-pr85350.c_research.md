# Research: sources/gcc/gcc/testsuite/gcc.misc-tests/gcov-pr85350.c

## Purpose
This file is a gcov regression test that encodes a minimized control-flow pattern from gcov-pr85350. It exists to make GCC emit coverage notes/counters for a specific edge case and then let `run-gcov` verify that executed and non-executed lines keep the expected counts.

## Important APIs/Data Structures
Named functions visible in the file include main. Important declared types/data structures include struct s1, struct s2.

## Control Flow
Control flow is intentionally tiny: one helper or `main` exercises the target statement pattern once, then `run-gcov` inspects the emitted `.gcov` result.

## Dependencies
Dependencies are intentionally narrow; most tests rely only on the compiler, the DejaGnu harness, and any explicitly included target headers.

## Integration Points
Integration happens through the gcov workflow: compile with `-fprofile-arcs -ftest-coverage`, execute the binary when `dg-do run` is present, then invoke `run-gcov` to compare inline `count(...)` annotations against emitted coverage output. Observed harness directives include dg-options "-fprofile-arcs -ftest-coverage" , dg-do run .

## Risks
These tests are brittle by design: tiny changes in CFG construction, debug line mapping, or gcov formatting can change counts without changing user-visible semantics.

## Test/Build Signals
Primary harness action: dg-do run . Notable build options: dg-options "-fprofile-arcs -ftest-coverage" . Coverage artifacts are part of the oracle; the binary must be instrumented and, for `dg-do run` cases, executed before validation.
