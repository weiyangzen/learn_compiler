# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/target-device-ancestor-3.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `requires`, `target`; driven through routine `foo`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp requires reverse_offload`; `#pragma omp target device (ancestor: 1)`; `#pragma omp target device (device_num: 1)`; `#pragma omp target device (1)`
- External APIs/helpers used to make the test compile or express runtime contracts: `"C" {
#endif

int omp_get_num_teams (void)`

## Control Flow
- Top-level routines: `foo`.
- The file sequences 4 OpenMP pragma lines around 1 loop construct.
- DejaGnu annotations turn the control path into an oracle with 1 unique expected error pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- Symbol dependencies visible in the source: `"C" {
#endif

int omp_get_num_teams (void)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `OpenMP runtime API call '\[^\n\r]*omp_get_num_teams\[^\n\r]*' in a region with 'device\\(ancestor\\)' clause`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 39 lines, 4 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Expected diagnostic signals: 1 unique `dg-error` pattern.
