# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-2.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-2.c`. It exercises pR c/65467 under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `f1`, `f2`, `f3`. Key directive-level APIs are `#pragma omp for /* { dg-error "'_Atomic' iteration variable 'i'" } */`, `#pragma omp parallel for /* { dg-error "'_Atomic' iteration variable 'i'" } */`, `#pragma omp simd /* { dg-error "'_Atomic' iteration variable 'i'" } */`, `#pragma omp parallel for simd /* { dg-error "'_Atomic' iteration variable 'i'" } */`, `#pragma omp for simd /* { dg-error "'_Atomic' iteration variable 'i'" } */`, `#pragma omp for /* { dg-error "'_Atomic' iteration variable 'j'" } */`, `#pragma omp parallel for /* { dg-error "'_Atomic' iteration variable 'j'" } */`, `#pragma omp simd /* { dg-error "'_Atomic' iteration variable 'j'" } */` plus 10 more directive instances. Language-extension surfaces explicitly exercised here include `_Atomic`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 18 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=c11`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=c11`. Expected harness checks include 18 expected error annotation(s).
