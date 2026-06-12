# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/attrs-18.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/attrs-18.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Key directive-level APIs are `#pragma omp begin declare target`, `#pragma omp begin declare target device_type (any)`, `#pragma omp end declare target`, `#pragma omp end declare target`, `#pragma omp end declare target /* { dg-error "'begin declare target' in attribute syntax terminated with 'end declare target' in pragma syntax" } */`, `#pragma omp begin declare target`, `#pragma omp begin declare target device_type (host)`, `#pragma omp end declare target /* { dg-error "'begin declare target' in attribute syntax terminated with 'end declare target' in pragma syntax" } */` plus 8 more directive instances.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 16 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-fopenmp -std=c23`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-fopenmp -std=c23`. Expected harness checks include 8 expected error annotation(s).
