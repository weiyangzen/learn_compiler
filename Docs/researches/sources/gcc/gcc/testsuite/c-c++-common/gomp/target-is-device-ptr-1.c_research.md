# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/target-is-device-ptr-1.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `target`; driven through routine `foo`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp target is_device_ptr(x) is_device_ptr(x) /* { dg-error "'x' appears more than once in data clauses" } */`; `#pragma omp target private(x) is_device_ptr(x) /*{ dg-error "'x' appears more than once in data clauses" } */`; `#pragma omp target is_device_ptr(x) private(x) /*{ dg-error "'x' appears more than once in data clauses" } */`; `#pragma omp target firstprivate(x) is_device_ptr(x) /*{ dg-error "'x' appears more than once in data clauses" } */`; `#pragma omp target is_device_ptr(x) map(x) /* { dg-error "'x' appears both in data and map clauses" } */`; `#pragma omp target map(x) is_device_ptr(x) /* { dg-error "'x' appears both in data and map clauses" } */`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `foo`.
- The file sequences 6 OpenMP pragma lines around 1 loop construct.
- DejaGnu annotations turn the control path into an oracle with 2 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `'x' appears more than once in data clauses`; `'x' appears both in data and map clauses`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 22 lines, 6 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Expected diagnostic signals: 2 unique `dg-error` patterns.
