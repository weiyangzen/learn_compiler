# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/Wparentheses-2.c

## Purpose
PR c/70436 It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is omp declare, omp distribute, omp parallel, omp target. Key clauses under test include declare, target, collapse.

## Important APIs/Data Structures
Top-level functions: `f1()`, `f2()`, `f3()`, `f4()`. Notable globals/macros: `int a, b, c;`. Directive/API surface: `#pragma omp declare`, `#pragma omp distribute`, `#pragma omp parallel`, `#pragma omp target`. Important clause/data-shape coverage: `declare`, `target`, `collapse`.

## Control Flow
The file is organized as 4 helper/test functions (`f1`, `f2`, `f3`, `f4`), usually one per variant or regression scenario. Syntactic flow markers in the source include 63 `for` loop(s), 91 conditional site(s).

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wparentheses -Wno-deprecated-openmp" }. Directive expectation mix: `dg-warning` x21. Representative signals: `{ dg-additional-options "-Wparentheses -Wno-deprecated-openmp" }` | `if (a) /* { dg-warning "ambiguous" }` | `if (a) /* { dg-warning "ambiguous" }` | `if (b) /* { dg-warning "ambiguous" }`.
