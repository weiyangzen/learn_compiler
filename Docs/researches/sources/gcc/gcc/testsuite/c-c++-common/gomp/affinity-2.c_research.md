# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-2.c

## Purpose
OpenMP testsuite file covering omp threadprivate, omp task. It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is omp threadprivate, omp task. Key clauses under test include private, affinity.

## Important APIs/Data Structures
Top-level functions: `foo2()`, `foo3()`, `foo4()`, `foo5()`, `foo6()`. Notable globals/macros: `extern int a[][10], a2[][10];`, `int b[10], c[10][2], d[10], e[10], f[10];`, `int b2[10], c2[10][2], d2[10], e2[10], f2[10];`, `int k[10], l[10], m[10], n[10], o;`, `int *p;`, `int t[10];`. Data structures under test: `struct T`, `struct S`, `struct U`. Directive/API surface: `#pragma omp threadprivate`, `#pragma omp task`. Important clause/data-shape coverage: `private`, `affinity`.

## Control Flow
The file is organized as 5 helper/test functions (`foo2`, `foo3`, `foo4`, `foo5`, `foo6`), usually one per variant or regression scenario. For the OpenMP affinity cases, control flow is secondary to the clause expressions: the compiler mostly evaluates iterators, array sections, and type/range legality at parse/semantic time.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test. Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: { dg-do compile { target { c || c++23_down } } }. Options: { dg-options "-fopenmp" }; { dg-additional-options "-Wno-volatile" { target c++ } }. Directive expectation mix: `dg-error` x48. Representative signals: `{ dg-do compile { target { c || c++23_down } } }` | `{ dg-options "-fopenmp" }` | `#pragma omp task affinity( bar[2:5]) /* { dg-error "is not a variable" }` | `#pragma omp task affinity( k[0.5:]) /* { dg-error "low bound \[^\n\r]* of array section does not have integral type" }`.
