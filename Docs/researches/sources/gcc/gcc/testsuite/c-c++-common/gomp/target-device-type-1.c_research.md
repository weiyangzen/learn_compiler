# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/target-device-type-1.c

## Purpose
- acts as a structure-sensitive compile test that checks GCC tree dumps after pragma expansion; covers pragma families such as `target`; driven through routine `f`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp target`; `#pragma omp target device_type ( any )`; `#pragma omp target device_type ( nohost )  // { dg-message "sorry, unimplemented: only the 'device_type\\(any\\)' is supported" }`; `#pragma omp target device_type ( host )`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `f`.
- The file sequences 4 OpenMP pragma lines around 1 loop construct.
- DejaGnu annotations turn the control path into an oracle with 1 compiler note/message expectation.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fdump-tree-gimple`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- `dg-final` dump scanning integrates the source with GCC internal dump output, so both parsing and later tree representation matter.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `sorry, unimplemented: only the 'device_type\\(any\\)' is supported`.
- Tree-dump matching is brittle with respect to internal formatting or pragma reordering, not just true semantic regressions.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 24 lines, 4 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fdump-tree-gimple`.
- Expected diagnostic signals: 1 `dg-message` pattern.
- Final verification directives: `scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\)\[\\r\\n\]" 1 "gimple"`; `scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\) device_type\\(any\\)" 1 "gimple"`; `scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\) device_type\\(nohost\\)" 1 "gimple"`; `scan-tree-dump-times "#pragma omp target num_teams\\(-2\\) thread_limit\\(0\\) device_type\\(host\\)" 1 "gimple"`.
