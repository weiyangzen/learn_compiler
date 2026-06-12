# Research: sources/gcc/gcc/testsuite/c-c++-common/analyzer/first-field-1.c

## Purpose
This file is a focused analyzer diagnostic regression that locks in the warning behavior for a very small source pattern.

## Important APIs/data structures
- Defined functions: `test`
- Named structs/types in play: `struct base_obj`, `struct sub_obj`
- Analyzer intrinsics: `__analyzer_eval`

## Control flow
- `test` (lines 14-24): uses `__analyzer_eval` to pin expected lattice facts; expects diagnostics including `TRUE`.

## Dependencies
- Headers: `"../../gcc.dg/analyzer/analyzer-decls.h"`
- Uses `analyzer-decls.h` declarations for GCC-specific intrinsics and test helpers

## Integration points
- Runs as a DejaGnu/GCC testsuite case under `c-c++-common/analyzer`, so success is defined by matching the inline `dg-*` expectations rather than by runtime behavior

## Risks
- diagnostic text and path construction are part of the contract, so changes in warning wording, event numbering, or feasibility pruning can break the test even when the underlying analysis is still close.

## Test/build signals
- Expected warnings: `TRUE`
