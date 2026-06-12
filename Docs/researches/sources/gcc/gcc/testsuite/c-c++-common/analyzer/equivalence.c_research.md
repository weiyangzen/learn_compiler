# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/equivalence.c

## Purpose
This file checks equivalence-class reasoning by asserting precise TRUE/FALSE/UNKNOWN outcomes for related symbolic values.

## Important APIs/data structures
- Defined functions: `test`
- Analyzer intrinsics: `__analyzer_eval`

## Control flow
- `test` (lines 3-31): uses `__analyzer_eval` to pin expected lattice facts; has conditional branches that split analyzer state; expects diagnostics including `TRUE`, `FALSE`.

## Dependencies
- Headers: `"analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `TRUE`, `FALSE`, `UNKNOWN`
