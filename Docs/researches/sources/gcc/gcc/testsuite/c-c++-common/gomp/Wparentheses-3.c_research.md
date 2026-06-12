# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/Wparentheses-3.c

## Purpose
PR c/70436 It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is omp for, omp parallel, omp taskloop, omp critical. Key clauses under test include loop, collapse.

## Important APIs/Data Structures
Top-level functions: `f1()`, `f2()`. Notable globals/macros: `int a, b, c;`. Directive/API surface: `#pragma omp for`, `#pragma omp parallel`, `#pragma omp taskloop`, `#pragma omp critical`, `#pragma omp simd`. Important clause/data-shape coverage: `loop`, `collapse`.

## Control Flow
The file is organized as 2 helper/test functions (`f1`, `f2`), usually one per variant or regression scenario. Syntactic flow markers in the source include 45 `for` loop(s), 1 `while` loop(s), 74 conditional site(s).

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wparentheses -fno-openmp -Wno-deprecated-openmp" }. Directive expectation mix: `dg-warning` x19. Representative signals: `{ dg-additional-options "-Wparentheses -fno-openmp -Wno-deprecated-openmp" }` | `if (a) /* { dg-warning "ambiguous" }` | `if (a) /* { dg-warning "ambiguous" }` | `if (a) /* { dg-warning "ambiguous" }`.
