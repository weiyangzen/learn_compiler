# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/scan-6.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `simd`, `scan`; driven through routines `s1`, `s2`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp simd collapse(3) reduction (inscan, +:r)`; `#pragma omp scan exclusive (r)  /* { dg-warning "'#pragma omp scan' with zero preceding executable statements" } */`; `#pragma omp simd collapse(3) reduction (inscan, +:r)`; `#pragma omp scan exclusive (r)  /* { dg-warning "'#pragma omp scan' with zero succeeding executable statements" } */`; `#pragma omp simd collapse(3) reduction (inscan, +:r)`; `#pragma omp scan inclusive (r)`; `#pragma omp simd collapse(3) reduction (inscan, +:r)  /* { dg-error "'r' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause" } */`; `#pragma omp simd collapse(3) reduction (inscan, +:r)  /* { dg-error "'r' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause" } */`; ...
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `s1`, `s2`.
- The file sequences 15 OpenMP pragma lines around 24 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 6 unique expected error patterns, 2 warning expectations.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'r' specified in 'inscan' 'reduction' clause but not in 'scan' directive clause`; `expected '#pragma omp scan'`; `'#pragma omp scan' with zero preceding executable statements`.
- Loop-form rules are sensitive to canonicalization details, so parser or gimplification changes can affect clause legality and structured-block checks.

## Test/Build Signals
- Source size signal: 95 lines, 15 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 6 unique `dg-error` patterns, 2 `dg-warning` patterns.
