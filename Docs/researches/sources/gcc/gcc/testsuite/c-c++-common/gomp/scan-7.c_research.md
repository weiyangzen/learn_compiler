# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/scan-7.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `for`, `tile`, `scan`, `unroll`; driven through routines `foo`, `bar`, `baz`, `qux`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp for reduction (inscan, +: a) /* { dg-error "'a' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause" } */`; `#pragma omp tile sizes (2)`; `#pragma omp scan inclusive (a) /* { dg-error "'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause" } */`; `#pragma omp for collapse (2) reduction (inscan, +: a) /* { dg-error "'a' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause" } */`; `#pragma omp tile sizes (3)`; `#pragma omp scan exclusive (a) /* { dg-error "'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause" } */`; `#pragma omp for reduction (inscan, +: a) /* { dg-error "'a' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause" } */`; `#pragma omp unroll partial (2)`; ...
- Global or file-scope state referenced by the test: `a`

## Control Flow
- Top-level routines: `foo`, `bar`, `baz`, `qux`.
- The file sequences 12 OpenMP pragma lines around 6 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 2 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'a' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause`; `'#pragma omp scan' may only be used in a loop construct with 'inscan' 'reduction' clause`.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.

## Test/Build Signals
- Source size signal: 55 lines, 12 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 2 unique `dg-error` patterns.
