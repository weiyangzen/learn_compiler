# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/single1.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `single`; driven through routine `foo`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp single copyprivate (i)`; `#pragma omp single nowait`; `#pragma omp single copyprivate (i) nowait	/* { dg-error "clause must not be used together with" } */`; `#pragma omp single nowait copyprivate (i)	/* { dg-error "clause must not be used together with" } */`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `foo`.
- The file sequences 4 OpenMP pragma lines around 1 loop construct.
- DejaGnu annotations turn the control path into an oracle with 1 unique expected error pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `clause must not be used together with`.

## Test/Build Signals
- Source size signal: 15 lines, 4 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fopenmp`.
- Expected diagnostic signals: 1 unique `dg-error` pattern.
