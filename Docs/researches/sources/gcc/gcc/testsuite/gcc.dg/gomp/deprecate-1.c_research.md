# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/deprecate-1.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/deprecate-1.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `bar`. Externally declared or prototype-only functions include `foo`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Key directive-level APIs are `#pragma omp declare simd linear (val(a) : 1) /* { dg-warning "specifying the list items as arguments to the modifiers is deprecated since OpenMP 5.2" } */`, `#pragma omp declare simd linear (val(a) : 1)`, `#pragma omp declare simd linear (val(b)) /* { dg-warning "specifying the list items as arguments to the modifiers is deprecated since OpenMP 5.2" } */`, `#pragma omp declare simd linear (val(b))`, `#pragma omp declare target to (v) /* { dg-warning "'to' clause with 'declare target' deprecated since OpenMP 5.2, use 'enter'" } */`, `#pragma omp declare target to (v)`, `#pragma omp parallel reduction (-:r) /* { dg-warning "'-' operator for reductions deprecated in OpenMP 5.2" } */`, `#pragma omp parallel reduction (-:r)` plus 16 more directive instances.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 24 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-fdiagnostics-show-caret -Wdeprecated-openmp`. The file also depends on external declarations such as `foo`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-fdiagnostics-show-caret -Wdeprecated-openmp`. Expected harness checks include 11 expected warning annotation(s).
