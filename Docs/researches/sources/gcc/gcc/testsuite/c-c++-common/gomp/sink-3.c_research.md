# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/sink-3.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `parallel`, `ordered`; driven through routine `foo`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp parallel for ordered(1)`; `#pragma omp ordered depend(sink:poo-1,paa+1) /* { dg-error "poo.*declared.*paa.*declared" } */`; `#pragma omp ordered depend(source)`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `foo`.
- The file sequences 3 OpenMP pragma lines around 2 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 1 unique expected error pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp`, `-Wno-deprecated-openmp`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `poo.*declared.*paa.*declared`.

## Test/Build Signals
- Source size signal: 20 lines, 3 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fopenmp`, `-Wno-deprecated-openmp`.
- Expected diagnostic signals: 1 unique `dg-error` pattern.
