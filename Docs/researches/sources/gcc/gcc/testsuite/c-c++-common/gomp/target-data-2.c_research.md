# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/target-data-2.c

## Purpose
- acts as a structure-sensitive compile test that checks GCC tree dumps after pragma expansion; covers pragma families such as `target`; driven through routines `copyin`, `copyout`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp target enter data map(x) map(tofrom: y) map(always, tofrom: z)`; `#pragma omp target exit data map(x) map(tofrom: y) map(always, tofrom: z)`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `copyin`, `copyout`.
- The file sequences 2 OpenMP pragma lines.
- The pass succeeds only if the final tree dump matches the expected pragma ordering or lowering pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fdump-tree-original`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- `dg-final` dump scanning integrates the source with GCC internal dump output, so both parsing and later tree representation matter.

## Risks
- Because this test relies on acceptance rather than explicit runtime assertions, silent semantic drift could pass unless another phase rejects the construct or changes dump output.
- Tree-dump matching is brittle with respect to internal formatting or pragma reordering, not just true semantic regressions.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 20 lines, 2 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Requested compiler flags: `-fdump-tree-original`.
- No direct diagnostic expectation is embedded; success depends on compiling cleanly and satisfying final dump scans.
- Final verification directives: `scan-tree-dump-times "#pragma omp target enter data map\\(always,to:z\\) map\\(to:y\\) map\\(to:x\\)" 1 "original"`; `scan-tree-dump-times "#pragma omp target exit data map\\(always,from:z\\) map\\(from:y\\) map\\(from:x\\)" 1 "original"`.
