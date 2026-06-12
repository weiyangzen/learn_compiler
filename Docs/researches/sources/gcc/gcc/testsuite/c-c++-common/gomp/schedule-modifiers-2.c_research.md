# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/schedule-modifiers-2.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `for`; driven through routine `foo`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp for simd schedule(simd, static)	/* { dg-error "expected ':'" } */`; `#pragma omp for simd schedule(monotonic, dynamic)	/* { dg-error "expected ':'" } */`; `#pragma omp for simd schedule(nonmonotonic, guided, 1)	/* { dg-error "expected ':'" } */`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `foo`.
- The file sequences 3 OpenMP pragma lines around 3 loop constructs.
- DejaGnu annotations turn the control path into an oracle with 1 unique expected error pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `expected ':'`.

## Test/Build Signals
- Source size signal: 14 lines, 3 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 1 unique `dg-error` pattern.
