# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/reduction-task-2.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `for`, `sections`, `section`, `scope`, `simd`, `parallel`; driven through routine `bar`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp for reduction (task, +: v) nowait	/* { dg-error "'task' reduction modifier on a construct with a 'nowait' clause" } */`; `#pragma omp sections nowait reduction (task, +: v)	/* { dg-error "'task' reduction modifier on a construct with a 'nowait' clause" } */`; `#pragma omp section`; `#pragma omp scope reduction (task, +: v) nowait	/* { dg-error "'task' reduction modifier on a construct with a 'nowait' clause" } */`; `#pragma omp simd reduction (task, +: v)	/* { dg-error "invalid 'task' reduction modifier on construct other than 'parallel', 'for', 'sections' or 'scope'" } */`; `#pragma omp for simd reduction (task, +: v)	/* { dg-error "invalid 'task' reduction modifier on construct combined with 'simd'" } */`; `#pragma omp parallel for simd reduction (task, +: v)	/* { dg-error "invalid 'task' reduction modifier on construct combined with 'simd'" } */`; `#pragma omp teams distribute parallel for simd reduction (task, +: v)	/* { dg-error "invalid 'task' reduction modifier on construct combined with 'simd'" } */`; ...
- Global or file-scope state referenced by the test: `v`
- External APIs/helpers used to make the test compile or express runtime contracts: `void foo (int)`

## Control Flow
- Top-level routines: `bar`.
- The file sequences 12 OpenMP pragma lines around 8 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 4 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- Symbol dependencies visible in the source: `void foo (int)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- Tasking pragmas connect the case to task graph construction, detach/depend handling, and task-scope data-sharing checks.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'task' reduction modifier on a construct with a 'nowait' clause`; `invalid 'task' reduction modifier on construct other than 'parallel', 'for', 'sections' or 'scope'`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.
- Task constructs combine data-sharing and synchronization rules, which makes clause interaction regressions easy to introduce during front-end refactoring.

## Test/Build Signals
- Source size signal: 42 lines, 12 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 4 unique `dg-error` patterns.
