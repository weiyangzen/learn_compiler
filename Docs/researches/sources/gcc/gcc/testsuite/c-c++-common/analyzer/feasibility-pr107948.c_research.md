# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/feasibility-pr107948.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `foo`, `test_ge_zero`, `test_gt_zero`
- Analyzer intrinsics: `__analyzer_eval`, `__analyzer_dump_path`

## Control flow
- `foo` (lines 3-19): uses `__analyzer_eval` to pin expected lattice facts; contains `__analyzer_dump_path` as an infeasible-path sentinel; has conditional branches that split analyzer state; expects diagnostics including `TRUE`.
- `test_ge_zero` (lines 21-34): uses `__analyzer_eval` to pin expected lattice facts; has conditional branches that split analyzer state; expects diagnostics including `TRUE`, `UNKNOWN`.
- `test_gt_zero` (lines 36-49): uses `__analyzer_eval` to pin expected lattice facts; has conditional branches that split analyzer state; expects diagnostics including `TRUE`, `FALSE`.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.
- the file is guarding against false positives, so over-eager state merging or nullness/resource heuristics are the main regression risk.

## Test/build signals
- Expected warnings: `TRUE`, `UNKNOWN`, `FALSE`
- Forbidden diagnostics: `path`, `uninit`
