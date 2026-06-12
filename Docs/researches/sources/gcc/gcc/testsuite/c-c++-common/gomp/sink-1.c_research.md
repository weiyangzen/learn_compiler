# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/sink-1.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `parallel`, `ordered`, `task`, `for`; driven through routines `main`, `foo`, `baz`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp parallel for ordered(2)`; `#pragma omp ordered depend(out:i) /* { dg-error "invalid depend kind" } */`; `#pragma omp ordered depend(sink:i,j-1)`; `#pragma omp ordered depend(sink:i-1,j+2)`; `#pragma omp task depend(sink:i+3) /* { dg-error "only allowed in 'omp ordered'" } */`; `#pragma omp ordered depend(source) /* { dg-error "'depend' clause must be closely nested" } */`; `#pragma omp parallel for ordered(2)`; `#pragma omp ordered depend(source)`; ...
- Global or file-scope state referenced by the test: `array`
- External APIs/helpers used to make the test compile or express runtime contracts: `void bark (void)`

## Control Flow
- Top-level routines: `main`, `foo`, `baz`.
- The file sequences 21 OpenMP pragma lines around 16 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 6 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp -Wunknown-pragmas -Werror`, `-Wno-deprecated-openmp`.
- Symbol dependencies visible in the source: `void bark (void)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Tasking pragmas connect the case to task graph construction, detach/depend handling, and task-scope data-sharing checks.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `invalid depend kind`; `only allowed in 'omp ordered'`.
- Task constructs combine data-sharing and synchronization rules, which makes clause interaction regressions easy to introduce during front-end refactoring.

## Test/Build Signals
- Source size signal: 98 lines, 21 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fopenmp -Wunknown-pragmas -Werror`, `-Wno-deprecated-openmp`.
- Expected diagnostic signals: 6 unique `dg-error` patterns.
