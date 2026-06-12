# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/pragma-omp-unknown.c

## Purpose
- acts as a structure-sensitive compile test that checks GCC tree dumps after pragma expansion; covers pragma families such as `X`.

## Important APIs/Data Structures
- OpenMP directives under test: `#pragma omp X`
- Data is mostly carried by local loop indices, scalars, pointers, or arrays declared inside the test routines rather than by custom file-scope structures.

## Control Flow
- The file sequences 1 OpenMP pragma line around 1 loop construct.
- The pass succeeds only if the final tree dump matches the expected pragma ordering or lowering pattern.

## Dependencies
- Build harness dependency: GCC testsuite `dg-*` directives embedded in comments drive compile mode, option selection, and expected diagnostics.
- Compiler options requested by the source: `-fopenmp`.
- The test is intentionally lightweight and avoids extra headers or helper libraries beyond whatever the OpenMP-enabled compiler front end supplies.

## Integration Points
- Primary integration point: the `c-c++-common/gomp` testsuite lane, which exercises shared C/C++ OpenMP parsing and semantic analysis.
- `dg-final` dump scanning integrates the source with GCC internal dump output, so both parsing and later tree representation matter.

## Risks
- Because this test relies on acceptance rather than explicit runtime assertions, silent semantic drift could pass unless another phase rejects the construct or changes dump output.
- Tree-dump matching is brittle with respect to internal formatting or pragma reordering, not just true semantic regressions.

## Test/Build Signals
- Source size signal: 10 lines, 1 OpenMP pragma occurrence.
- `dg-do` mode: `preprocess`.
- Requested compiler flags: `-fopenmp`.
- No direct diagnostic expectation is embedded; success depends on compiling cleanly and satisfying final dump scans.
- Final verification directives: `scan-file pragma-omp-unknown.i "#pragma omp UNKNOWN1"`; `scan-file pragma-omp-unknown.i "#pragma omp UNKNOWN2"`.
