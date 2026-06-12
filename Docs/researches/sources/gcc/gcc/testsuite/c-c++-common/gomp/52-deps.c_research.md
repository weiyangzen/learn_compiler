# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/52-deps.c

## Purpose
tests for deprecation of 'to' clause with 'declare target' and the '-' It is primarily a front-end diagnostic test that expects specific errors, warnings, or optimization notes. The main directive surface is omp declare, omp target, omp parallel. Key clauses under test include declare, target, enter, reduction.

## Important APIs/Data Structures
Top-level functions: `foo()`, `main()`. Notable globals/macros: `int x = 24;`. Directive/API surface: `#pragma omp declare`, `#pragma omp target`, `#pragma omp parallel`. Important clause/data-shape coverage: `declare`, `target`, `enter`, `reduction`.

## Control Flow
The file is organized as 2 helper/test functions (`foo`, `main`), usually one per variant or regression scenario. Syntactic flow markers in the source include 2 `for` loop(s). Several loop nests are intentionally layered so the compiler must propagate or reject reduction state across nested `loop` constructs and combined constructs.

## Dependencies
The file is nearly self-contained and relies mainly on compiler pragmas plus any builtins implicitly provided by GCC. Compiler/test dependencies: OpenMP front end parsing and lowering.

## Integration Points
Integration is mostly through DejaGnu compile-time expectations attached inline to the source with `dg-error`, `dg-warning`, `dg-note`, `dg-message`, or `dg-bogus` markers.

## Risks
The checks are brittle to wording changes in diagnostics or optimization notes; even semantically equivalent messages can break the test.

## Test/Build Signals
Mode: default testsuite compilation mode inferred from the harness comments and file location. Directive expectation mix: `dg-warning` x3. Representative signals: `#pragma omp declare target to(x)	// { dg-warning "'to' clause with 'declare target' deprecated since OpenMP 5.2, use 'enter' \\\[-Wdeprecated-openmp\\\]" }` | `#pragma omp declare target to(foo)	// { dg-warning "'to' clause with 'declare target' deprecated since OpenMP 5.2, use 'enter' \\\[-Wdeprecated-openmp\\\]" }` | `#pragma omp parallel for reduction(-: result) // { dg-warning "'-' operator for reductions deprecated in OpenMP 5.2 \\\[-Wdeprecated-openmp\\\]" }`.
