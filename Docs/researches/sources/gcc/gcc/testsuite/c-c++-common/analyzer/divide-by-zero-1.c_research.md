# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/divide-by-zero-1.c

## Purpose
This file checks division and modulo-by-zero detection. The cases are intentionally tiny so the expected warning comes only from value propagation, not from unrelated control-flow noise.

## Important APIs/data structures
- Defined functions: `return_zero`, `test_div`, `test_mod`
- Analyzer intrinsics: `__analyzer_eval`

## Control flow
- `return_zero` (lines 3-7): is intentionally small and mostly checks that this construct compiles under the analyzer.
- `test_div` (lines 9-13): uses `__analyzer_eval` to pin expected lattice facts; calls local helpers `return_zero`; expects diagnostics including `division by zero \\\[-Wanalyzer-div-by-zero\\\]`.
- `test_mod` (lines 15-19): uses `__analyzer_eval` to pin expected lattice facts; calls local helpers `return_zero`; expects diagnostics including `division by zero \\\[-Wanalyzer-div-by-zero\\\]`.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `division by zero \\\[-Wanalyzer-div-by-zero\\\]`
- Path/event notes: `value originates here`
