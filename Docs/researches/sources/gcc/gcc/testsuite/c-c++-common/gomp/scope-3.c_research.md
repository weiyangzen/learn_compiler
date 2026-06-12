# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/scope-3.c

## Purpose
- acts as a compile-focused regression test for OpenMP parsing and semantic handling; covers pragma families such as `scope`; driven through routines `foo`, `bar`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp scope nowait`; `#pragma omp scope`
- External APIs/helpers used to make the test compile or express runtime contracts: `#ifdef __cplusplus
"C"
#endif
void abort ()`

## Control Flow
- Top-level routines: `foo`, `bar`.
- The file sequences 2 OpenMP pragma lines.
- Success is primarily determined by clean compilation under the annotated OpenMP flags.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- No file-local `dg-options` override is present, so the test relies on the default harness configuration for this directory.
- Symbol dependencies visible in the source: `#ifdef __cplusplus
"C"
#endif
void abort ()`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.

## Risks
- Because this test relies on acceptance rather than explicit runtime assertions, silent semantic drift could pass unless another phase rejects the construct or changes dump output.

## Test/Build Signals
- Source size signal: 21 lines, 2 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- No direct diagnostic expectation is embedded; success depends on compiling cleanly.
