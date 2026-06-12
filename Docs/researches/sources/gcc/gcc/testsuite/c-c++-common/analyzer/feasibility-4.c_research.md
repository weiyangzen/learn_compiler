# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/feasibility-4.c

## Purpose
This file is a focused false-positive regression that keeps a previously misdiagnosed pattern in the testsuite.

## Important APIs/data structures
- Defined functions: `test_1`, `empty_local_fn`, `test_2`, `test_3`
- Analyzer intrinsics: `__analyzer_dump_path`
- Externally modeled APIs/calls: `rand`, `void`

## Control flow
- `test_1` (lines 5-13): contains `__analyzer_dump_path` as an infeasible-path sentinel; contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `path`.
- `empty_local_fn` (lines 15-15): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_2` (lines 18-29): contains `__analyzer_dump_path` as an infeasible-path sentinel; contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `path`.
- `test_3` (lines 31-42): contains `__analyzer_dump_path` as an infeasible-path sentinel; contains loop-driven path exploration; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `path`.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Forbidden diagnostics: `path`
