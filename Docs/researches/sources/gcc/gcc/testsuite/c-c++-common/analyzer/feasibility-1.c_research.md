# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/feasibility-1.c

## Purpose
This file is a focused false-positive regression that keeps a previously misdiagnosed pattern in the testsuite.

## Important APIs/data structures
- Defined functions: `test_1`, `test_2`, `test_3`, `called_by_test_4`, `test_4`, `test_5`, `test_6`, `called_by_test_6a`, ...
- Analyzer intrinsics: `__analyzer_dump_path`
- Externally modeled APIs/calls: `__builtin_free`

## Control flow
- `test_1` (lines 3-6): contains `__analyzer_dump_path` as an infeasible-path sentinel.
- `test_2` (lines 8-12): contains `__analyzer_dump_path` as an infeasible-path sentinel; has conditional branches that split analyzer state.
- `test_3` (lines 14-19): contains `__analyzer_dump_path` as an infeasible-path sentinel; has conditional branches that split analyzer state; uses `dg-bogus` checks to forbid false positives such as `path`.
- `called_by_test_4` (lines 22-22): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_4` (lines 23-33): contains `__analyzer_dump_path` as an infeasible-path sentinel; calls local helpers `called_by_test_4`; has conditional branches that split analyzer state.
- `test_5` (lines 37-43): contains `__analyzer_dump_path` as an infeasible-path sentinel; contains loop-driven path exploration.
- `test_6` (lines 49-61): contains `__analyzer_dump_path` as an infeasible-path sentinel; has conditional branches that split analyzer state.
- `called_by_test_6a` (lines 68-73): releases resources via `__builtin_free`.
- `test_6a` (lines 75-87): calls local helpers `called_by_test_6a`; has conditional branches that split analyzer state.
- `test_7` (lines 92-100): contains `__analyzer_dump_path` as an infeasible-path sentinel; contains loop-driven path exploration; has conditional branches that split analyzer state.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Forbidden diagnostics: `path`
- Path/event notes: `path`, `double-'free'`
