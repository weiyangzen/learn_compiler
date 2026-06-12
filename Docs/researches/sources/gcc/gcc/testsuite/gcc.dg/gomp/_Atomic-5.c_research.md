# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-5.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-5.c`. It exercises pR c/65467 under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `f1`, `f2`, `f3`. Important data-shape coverage comes from structs `S`. Key directive-level APIs are `#pragma omp target map(tofrom: a) /* { dg-error "'_Atomic' 'a' in 'map' clause" } */`, `#pragma omp target map(to: b) /* { dg-error "'_Atomic' 'b' in 'map' clause" } */`, `#pragma omp target map(from: b[1:1]) /* { dg-error "'_Atomic' 'b' in 'map' clause" } */`, `#pragma omp target map(to: c.a) /* { dg-error "'_Atomic' 'c.a' in 'map' clause" } */`, `#pragma omp target map(to: c.b[1]) /* { dg-error "'_Atomic' 'c.b' in 'map' clause" } */`, `#pragma omp target data map(c) /* { dg-error "'_Atomic' 'c' in 'map' clause" } */`, `#pragma omp target update to (c.a) /* { dg-error "'_Atomic' 'c.a' in 'to' clause" } */`, `#pragma omp target update from (c.b[1]) /* { dg-error "'_Atomic' 'c.b' in 'from' clause" } */` plus 9 more directive instances. Language-extension surfaces explicitly exercised here include `_Atomic`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 17 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=c11`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=c11`. Expected harness checks include 21 expected error annotation(s), 5 expected warning annotation(s).
