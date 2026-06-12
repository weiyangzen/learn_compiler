# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/teams-2.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `parallel`, `teams`, `target`, `for`, `single`, `master`; driven through routines `foo`, `bar`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp parallel`; `#pragma omp teams	/* { dg-error "'teams' construct must be closely nested inside of 'target' construct or not nested in any OpenMP construct" } */`; `#pragma omp teams`; `#pragma omp teams	/* { dg-error "only 'distribute', 'parallel' or 'loop' regions are allowed to be strictly nested inside 'teams' region" } */`; `#pragma omp target`; `#pragma omp parallel`; `#pragma omp teams	/* { dg-error "'teams' construct must be closely nested inside of 'target' construct or not nested in any OpenMP construct" } */`; `#pragma omp for`; ...
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `foo`, `bar`.
- The file sequences 48 OpenMP pragma lines around 5 loop constructs; control-flow edge cases include 1 `if` branch.
- DejaGnu annotations turn the control path into an oracle with 2 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-Wno-deprecated-openmp`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- Tasking pragmas connect the case to task graph construction, detach/depend handling, and task-scope data-sharing checks.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'teams' construct must be closely nested inside of 'target' construct or not nested in any OpenMP construct`; `only 'distribute', 'parallel' or 'loop' regions are allowed to be strictly nested inside 'teams' region`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.
- Task constructs combine data-sharing and synchronization rules, which makes clause interaction regressions easy to introduce during front-end refactoring.

## Test/Build Signals
- Source size signal: 120 lines, 48 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Requested compiler flags: `-Wno-deprecated-openmp`.
- Expected diagnostic signals: 2 unique `dg-error` patterns.
