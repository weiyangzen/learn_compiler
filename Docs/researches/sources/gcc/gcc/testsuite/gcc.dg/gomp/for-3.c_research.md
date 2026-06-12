# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/for-3.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/for-3.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`. Externally declared or prototype-only functions include `bar`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Key directive-level APIs are `#pragma omp for schedule // { dg-error "expected '\\('" }`, `#pragma omp for schedule static // { dg-error "expected '\\('" }`, `#pragma omp for schedule ( // { dg-error "invalid schedule kind" }`, `#pragma omp for schedule ( static // { dg-error "expected" }`, `#pragma omp for schedule ( static )`, `#pragma omp for schedule ( foo ) // { dg-error "invalid schedule kind" }`, `#pragma omp for schedule ( static 1 // { dg-error "expected" }`, `#pragma omp for schedule ( static 1 ) nowait // { dg-error "expected" }` plus 10 more directive instances.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 18 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
The file also depends on external declarations such as `bar`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Expected harness checks include 10 expected error annotation(s).
