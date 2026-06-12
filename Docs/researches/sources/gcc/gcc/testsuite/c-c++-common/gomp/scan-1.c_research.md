# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/scan-1.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `scan`, `for`, `teams`, `parallel`, `sections`, `section`; driven through routines `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp scan inclusive (a)	/* { dg-error "'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause" } */`; `#pragma omp scan exclusive (b)	/* { dg-error "'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause" } */`; `#pragma omp for reduction (inscan, +: a) reduction (+: b)	/* { dg-error "'inscan' and non-'inscan' 'reduction' clauses on the same construct" } */`; `#pragma omp scan inclusive (a)				/* { dg-error "" } */`; `#pragma omp for reduction (+: a) reduction (inscan, +: b)	/* { dg-error "'inscan' and non-'inscan' 'reduction' clauses on the same construct" } */`; `#pragma omp scan inclusive (b)				/* { dg-error "" } */`; `#pragma omp for reduction (inscan, +: e[ :2])			/* { dg-error "'inscan' 'reduction' clause with array section" } */`; `#pragma omp scan inclusive (a, e[ :2])			/* { dg-error "" } */`; ...
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, ....
- The file sequences 46 OpenMP pragma lines around 19 loop constructs; control-flow edge cases include 4 `if` branches, 1 `goto` transfer.
- Named labels participate in structured-block validation: `l1`.
- DejaGnu annotations turn the control path into an oracle with 21 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- Tasking pragmas connect the case to task graph construction, detach/depend handling, and task-scope data-sharing checks.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause`; `'inscan' and non-'inscan' 'reduction' clauses on the same construct`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.
- Task constructs combine data-sharing and synchronization rules, which makes clause interaction regressions easy to introduce during front-end refactoring.

## Test/Build Signals
- Source size signal: 211 lines, 46 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 21 unique `dg-error` patterns.
