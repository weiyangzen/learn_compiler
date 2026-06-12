# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/target-enter-data-1.c

## Purpose
- acts as a structure-sensitive compile test that checks GCC tree dumps after pragma expansion; covers pragma families such as `target`; driven through routine `func`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp target enter data map (to: f->vectors[m][ :n])`; `#pragma omp target enter data map (to: f->bars[n].vectors[ :m])`; `#pragma omp target enter data map (to: f->bars[n].vectors[ :f->bars[n].num_vectors])`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- Top-level routines: `func`.
- The file sequences 3 OpenMP pragma lines around 1 loop construct.
- The pass succeeds only if the final tree dump matches the expected pragma ordering or lowering pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp -fdump-tree-gimple`.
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
- Source size signal: 25 lines, 3 OpenMP pragma occurrences.
- `dg-do` mode: `compile`.
- Requested compiler flags: `-fopenmp -fdump-tree-gimple`.
- No direct diagnostic expectation is embedded; success depends on compiling cleanly and satisfying final dump scans.
- Final verification directives: `scan-tree-dump-times {map\(struct:\*f \[len: 1\]\) map\(alloc:[a-z0-9\._]+->vectors \[len: 0\]\) map\(to:\*_[0-9]+ \[len: _[0-9]+\]\) map\(attach:[a-z0-9\._]+->vectors \[bias: [^\]]+\]\) map\(attach:\*_[0-9]+ \[bias: [^\]]+\]\)`; `scan-tree-dump-times {map\(struct:\*\(f->bars \+ \(sizetype\) \(\([^\)]+\) n \* (?:16|8)\)\) \[len: 1\]\) map\(alloc:[a-z0-9\._]+->vectors \[len: 0\]\) map\(to:\*_[0-9]+ \[len: _[0-9]+\]\) map\(attach:[a-z0-9\._]+->vectors \[bias: [^\]]+\]\)`.
