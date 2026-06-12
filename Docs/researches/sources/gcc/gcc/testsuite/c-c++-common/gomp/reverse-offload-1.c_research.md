# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/reverse-offload-1.c

## Purpose
- acts as a structure-sensitive compile test that checks GCC tree dumps after pragma expansion; covers pragma families such as `requires`, `declare`, `target`, `end`; driven through routines `check_offload`, `called_in_target1`, `called_in_target2`, `tg_fn`, `my_func`, `main`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp requires reverse_offload`; `#pragma omp declare target`; `#pragma omp target device(ancestor : 1) map(tofrom: x2)`; `#pragma omp end declare target`; `#pragma omp target`; `#pragma omp target`; `#pragma omp target device ( ancestor:1 ) firstprivate(y) map(tofrom:x)`
- Global or file-scope state referenced by the test: `global_var`
- External APIs/helpers used to make the test compile or express runtime contracts: `int add_3 (int)`

## Control Flow
- Top-level routines: `check_offload`, `called_in_target1`, `called_in_target2`, `tg_fn`, `my_func`, `main`.
- The file sequences 7 OpenMP pragma lines; control-flow edge cases include 7 `if` branches.
- The pass succeeds only if the final tree dump matches the expected pragma ordering or lowering pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fdump-tree-omplower`, `-Wno-deprecated-openmp`.
- Symbol dependencies visible in the source: `int add_3 (int)`.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- Offloading-related pragmas connect this file to target mapping, device selection, and host/device clause validation paths in the compiler.
- `dg-final` dump scanning integrates the source with GCC internal dump output, so both parsing and later tree representation matter.

## Risks
- Because this test relies on acceptance rather than explicit runtime assertions, silent semantic drift could pass unless another phase rejects the construct or changes dump output.
- Tree-dump matching is brittle with respect to internal formatting or pragma reordering, not just true semantic regressions.
- Offloading clauses are specification-dense; regressions can appear as front-end acceptance bugs, incorrect mapping semantics, or target-specific gating differences.

## Test/Build Signals
- Source size signal: 91 lines, 7 OpenMP pragma occurrences.
- No explicit `dg-do` annotation appears in the file; the effective action comes from directory defaults or surrounding testsuite policy.
- Requested compiler flags: `-fdump-tree-omplower`, `-Wno-deprecated-openmp`.
- No direct diagnostic expectation is embedded; success depends on compiling cleanly and satisfying final dump scans.
- Final verification directives: `scan-tree-dump-times "omp declare target\[^ \]" 3 "omplower"`; `scan-tree-dump-times "__attribute__\\(\\(omp declare target\\)\\)\[\n\r\]*int called_in_target1" 1 "omplower"`; `scan-tree-dump-times "__attribute__\\(\\(omp declare target\\)\\)\[\n\r\]*int called_in_target2" 1 "omplower"`; `scan-tree-dump-times "__attribute__\\(\\(omp declare target\\)\\)\[\n\r\]*void tg_fn" 1 "omplower"`.
