# Research: sources/gcc/gcc/testsuite/gcc.dg/gomp/for-18.c

## Purpose
This file is a GCC OpenMP testsuite case for `sources/gcc/gcc/testsuite/gcc.dg/gomp/for-18.c`. It checks parsing, semantic analysis, or lowering of the OpenMP constructs present in the source under `compile` mode.

## Important APIs/Data Structures
Defined entry points and helper bodies include `foo`, `bar`. Key directive-level APIs are `#pragma omp parallel for num_threads (3 * i) schedule (dynamic, i * 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (dynamic, i * 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (dynamic, 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (dynamic, 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (guided, i * 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (guided, i * 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (guided, 4)`, `#pragma omp parallel for num_threads (3 * i) schedule (guided, 4)`.

## Control Flow
Control flow is dominated by 8 OpenMP/OpenACC directive site(s). Ordinary loop or block bodies are intentionally simple so that the test isolates scheduling, clause handling, lowering, or dump-generation behavior instead of application logic.

## Dependencies
Compiler configuration is part of the dependency surface: `-O -fopenmp -fdump-tree-ompexp`. At harness level it depends on GCC OpenMP support, the DejaGnu driver, and in many cases dump scanners that match the compiler-generated `GOMP_*` expansion or specific diagnostics.

## Integration Points
The file integrates into the GCC testsuite as a `compile` case through embedded DejaGnu directives in the source itself. `dg-final` post-processing is present (2 instance(s)), so success also depends on dump or RTL/tree scan patterns after compilation. Integration is not limited to pass/fail diagnostics; it also verifies that specific internal dump text survives the relevant compilation phase names recorded in the directives.

## Risks
Dump-based expectations are coupled to internal pass names and emitted text, so optimizer refactors or dump formatting changes can break the test without a user-visible regression. OpenMP cases are also sensitive to clause grammar changes and to whether lowering chooses combined runtime entry points or different canonical loop forms.

## Test/Build Signals
Primary signal: `compile`. Key flags: `-O -fopenmp -fdump-tree-ompexp`. Expected harness checks include 2 post-pass scan(s).
