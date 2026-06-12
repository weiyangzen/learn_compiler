# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/teams-3.c

## Purpose
- acts primarily as a negative compiler test that locks in OpenMP diagnostics; covers pragma families such as `teams`, `distribute`, `parallel`, `loop`; driven through routines `valid`, `invalid_nest`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp teams`; `#pragma omp distribute`; `#pragma omp parallel for`; `#pragma omp loop`; `#pragma omp teams`
- External APIs/helpers used to make the test compile or express runtime contracts: `"C" {
#endif

/* From omp.h  */
extern int omp_get_num_teams (void)`; `void omp_set_num_teams (int)`; `int omp_get_team_size (int)`; `int omp_get_team_num (void)`; `int omp_get_max_teams (void)`; `void omp_set_teams_thread_limit (int)`

## Control Flow
- Top-level routines: `valid`, `invalid_nest`.
- The file sequences 5 OpenMP pragma lines around 4 loop constructs; control-flow edge cases include 2 `if` branches.
- DejaGnu annotations turn the control path into an oracle with 5 unique expected error patterns.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- Symbol dependencies visible in the source: `"C" {
#endif

/* From omp.h  */
extern int omp_get_num_teams (void)`; `void omp_set_num_teams (int)`; `int omp_get_team_size (int)`; `int omp_get_team_num (void)`; `int omp_get_max_teams (void)`; `void omp_set_teams_thread_limit (int)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- Loop-oriented pragmas connect the case to canonical loop analysis, structured block validation, and OpenMP lowering for iteration spaces.

## Risks
- Diagnostic wording is part of the contract here; even harmless text churn can fail the test. Representative patterns include `OpenMP runtime API call '\[^\n\r]*omp_get_team_size\[^\n\r]*' strictly nested in a 'teams' region`; `OpenMP runtime API call '\[^\n\r]*omp_set_num_teams\[^\n\r]*' strictly nested in a 'teams' region`.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 64 lines, 5 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Expected diagnostic signals: 5 unique `dg-error` patterns.
