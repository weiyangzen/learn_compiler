# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/affinity-3.c

## Purpose
OpenMP testsuite file covering omp task, omp parallel, omp master. The source mostly exercises acceptance of valid directive combinations. The main directive surface is omp task, omp parallel, omp master. Key clauses under test include affinity.

## Important APIs/Data Structures
Top-level functions: `foo()`, `bar()`, `baz()`. Notable globals/macros: `int arr[64], arr2[64];`, `struct S { int a[4]; } k;`, `short arr4[4];`, `volatile int v;`. Data structures under test: `struct S`. Preprocessor items used by the test: `TEST_EQ`. Directive/API surface: `#pragma omp task`, `#pragma omp parallel`, `#pragma omp master`. Important clause/data-shape coverage: `affinity`.

## Control Flow
The file is organized as 3 helper/test functions (`foo`, `bar`, `baz`), usually one per variant or regression scenario. For the OpenMP affinity cases, control flow is secondary to the clause expressions: the compiler mostly evaluates iterators, array sections, and type/range legality at parse/semantic time.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
Target/language guards are part of the contract, so portability issues can show up as unexpected extra diagnostics or missing ones on different front ends.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Options: { dg-additional-options "-Wno-volatile" { target c++ } }; { dg-additional-options "-Wno-deprecated-openmp" }. Representative signals: `{ dg-additional-options "-Wno-volatile" { target c++ } }` | `{ dg-additional-options "-Wno-deprecated-openmp" }`.
