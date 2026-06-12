# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/attrs-11.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/attrs-11.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`, `bar`, `baz`. Externally declared or prototype-only functions include `f8`, `f34`; these act as placeholders for type checking, lowering, or unresolved-link tests rather than as implemented helpers here. Key directive-level APIs are `#pragma GCC diagnostic push`, `#pragma GCC diagnostic warning "-Wattributes"`, `#pragma GCC diagnostic pop`, `#pragma omp declare simd notinbranch`, `#pragma omp declare simd inbranch /* { dg-error "mixing OpenMP directives with attribute and pragma syntax on the same statement" } */`, `#pragma omp declare simd notinbranch`, `#pragma omp declare simd inbranch /* { dg-error "before '#pragma'" } */`, `#pragma omp parallel` plus 1 more directive instances. Language-extension surfaces explicitly exercised here include `asm`.

## Control Flow
This file is primarily parser/semantic-driver code rather than algorithmic code. It walks through 9 pragma-annotated construct(s), with each variant positioned so the compiler either accepts it or emits the nearby annotated diagnostic.

## Dependencies
Compiler configuration is part of the dependency surface: `-fopenmp -std=c23 -Wno-attributes`. The file also depends on external declarations such as `f8`, `f34`, which are used to make calls, type checks, or pragma clauses meaningful without defining full implementations here. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself.

## Risks
The main maintenance risk is diagnostic brittleness: wording, caret placement, or exact parse recovery behavior can change even when the underlying compiler behavior stays correct. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-fopenmp -std=c23 -Wno-attributes`. Expected harness checks include 43 expected error annotation(s), 3 expected warning annotation(s).
