# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-ifcvt-10.c

## Purpose
Stresses if-conversion so scalar control-flow in loops can become vector predicates or selects.

## Important APIs/data structures
Visible top-level functions are `foo`.

## Control flow
The visible control-flow skeleton contains 1 `for` loop(s) and 0 `while` loop(s). Branching and exit behavior includes 1 `if` branch(es), 1 `return` site(s). The file integrates primarily as a compile-time vectorizer probe, so the meaningful control flow is the loop pattern itself plus dump expectations.

## Dependencies
The source is largely self-contained and depends mainly on GCC builtins plus the testsuite harness semantics expressed in comments.

## Integration points
Explicit DejaGnu action: `compile`. Harness directives seen here include `dg-do`.

## Risks
The main risk is semantic drift in the reduced reproducer: a future cleanup can accidentally change the narrow loop shape that currently exercises the intended vectorizer corner case.

## Test/build signals
Source metrics: 11 line(s), 164 byte(s), 1 visible loop(s), and 1 top-level function definition(s). Build mode markers: compile. Harness markers: 1 total `dg-*` line(s), 0 dump-scan assertion(s), and 0 effective-target requirement(s). Compile-time signal: success is primarily determined by whether GCC accepts the source and emits the expected vectorizer dump evidence.
