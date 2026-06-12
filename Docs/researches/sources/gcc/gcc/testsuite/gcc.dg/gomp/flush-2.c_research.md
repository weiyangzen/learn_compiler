# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/flush-2.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/flush-2.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `f1`. Key directive-level APIs are `#pragma omp flush a /* { dg-error "expected" } */`, `#pragma omp flush ( /* { dg-error "expected identifier" } */`, `#pragma omp flush (b /* { dg-error "undeclared|expected|for each" } */`, `#pragma omp flush (c d) /* { dg-error "undeclared|expected" } */`, `#pragma omp flush (e) /* { dg-error "undeclared" } */`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 5 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Expected harness checks include 5 expected error annotation(s), 1 expected message annotation(s).
