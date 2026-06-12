# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/task-detach-1.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `task`, `parallel`; driven through routine `f`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp task detach (x) detach (y) /* { dg-error "too many 'detach' clauses on a task construct" } */`; `#pragma omp task mergeable detach (x) /* { dg-error "'detach' clause must not be used together with 'mergeable' clause" } */`; `#pragma omp task detach (x) mergeable /* { dg-error "'detach' clause must not be used together with 'mergeable' clause" } */`; `#pragma omp task detach (z) /* { dg-error "'detach' clause event handle has type 'int' rather than 'omp_event_handle_t'" } */`; `#pragma omp parallel master default (none) /* { dg-message "enclosing 'parallel'" } */`; `#pragma omp task detach (x) /* { dg-error "'x' not specified in enclosing 'parallel'" } */`; `#pragma omp task detach (x) default (none) /* This should work.  */`; `#pragma omp task detach (x) firstprivate (x) /* { dg-error "the event handle of a 'detach' clause should not be in a data-sharing clause" } */`; ...
- External APIs/helpers used to make the test compile or express runtime contracts: `void omp_fulfill_event (omp_event_handle_t)`

## Control Flow
- Top-level routines: `f`.
- The file sequences 9 OpenMP pragma lines around 1 loop construct.
- DejaGnu annotations turn the control path into an oracle with 5 unique expected error patterns, 1 compiler note/message expectation.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp -Wno-deprecated-openmp`.
- Symbol dependencies visible in the source: `void omp_fulfill_event (omp_event_handle_t)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Tasking pragmas connect the case to task graph construction, detach/depend handling, and task-scope data-sharing checks.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `too many 'detach' clauses on a task construct`; `'detach' clause must not be used together with 'mergeable' clause`; `enclosing 'parallel'`.
- Task constructs combine data-sharing and synchronization rules, which makes clause interaction regressions easy to introduce during front-end refactoring.

## Test/Build Signals
- Source size signal: 37 lines, 9 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fopenmp -Wno-deprecated-openmp`.
- Expected diagnostic signals: 5 unique `dg-error` patterns, 1 `dg-message` pattern.
