# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-3.c

## Purpose
This file is a GCC testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/_Atomic-3.c`. It exercises pR c/65467 under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `f1`, `f2`, `f3`, `f4`. Key directive-level APIs are `#pragma omp parallel reduction (+:i) /* { dg-error "'_Atomic' 'i' in 'reduction' clause" } */`, `#pragma omp declare reduction (foo: _Atomic int: omp_out += omp_in) initializer (omp_priv = omp_orig * 0) /* { dg-error "'_Atomic' qualified type in '#pragma omp declare reduction'" } */`, `#pragma omp declare reduction (bar: int: omp_out += omp_in) initializer (omp_priv = omp_orig * 0)`, `#pragma omp parallel reduction (bar:j)`, `#pragma omp parallel reduction (bar:i) /* { dg-error "'_Atomic' 'i' in 'reduction' clause" } */`, `#pragma omp parallel reduction (+:k) /* { dg-error "'_Atomic' 'k' in 'reduction' clause" } */`, `#pragma omp parallel reduction (+:k[1:2]) /* { dg-error "'_Atomic' \[^\n\r]* in 'reduction' clause" } */`, `#pragma omp simd aligned (p : 16) /* { dg-error "'_Atomic' 'p' in 'aligned' clause" } */` plus 9 more directive instances. Language-extension surfaces explicitly exercised here include `_Atomic`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 17 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-std=c11`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-std=c11`. Expected harness checks include 15 expected error annotation(s).
