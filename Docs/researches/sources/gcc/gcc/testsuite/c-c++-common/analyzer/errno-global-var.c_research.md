# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/errno-global-var.c

## Purpose
This file checks how the analyzer models `errno` across different access patterns. The test keeps the code minimal so changes in special casing for `errno` are easy to detect.

## Important APIs/data structures
- Defined functions: `test_reading_errno`, `test_setting_errno`, `test_storing_to_errno`
- Analyzer intrinsics: `__analyzer_eval`
- Externally modeled APIs/calls: `external_fn`

## Control flow
- `test_reading_errno` (lines 9-12): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_setting_errno` (lines 14-17): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_storing_to_errno` (lines 19-26): uses `__analyzer_eval` to pin expected lattice facts; expects diagnostics including `UNKNOWN`, `TRUE`.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `UNKNOWN`, `TRUE`
